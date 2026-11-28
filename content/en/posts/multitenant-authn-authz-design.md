---
title: "Why Are Multi-Tenant Authentication and Authorization Hard? How Users, Memberships, Sessions, and Tenant Policies Intertwine"
slug: multitenant-authn-authz-design
date: 2026-12-01
author: bmf-san
categories:
  - Architecture
tags:
  - Authentication
  - Authorization
  - SaaS
  - Architecture
  - System Design
description: "In SaaS products where one user belongs to several tenants, authentication, authorization, and per-tenant policies tangle inside a single login. This post covers five difficulties: the account model, the layers that guard tenant boundaries, sessions across tenants, the line between authentication and authorization, and ownership. It ends with what to decide before choosing technology."
translation_key: multitenant-authn-authz-design
draft: false
---

# Overview

I serve as chief of the Authentication and Authorization Platform Unit at SmartHR. On November 30, 2026, I spoke at an event on launching multi-product platforms, co-hosted by Loglass, LayerX, and SmartHR. My talk covered how we carve authentication out of a monolith.

In that talk, I said we left SAML and multi-tenant authentication outside the scope of the new authentication platform for now. By multi-tenant authentication, I mean the mechanism that lets a user who belongs to several tenants switch tenants and log in to each one. We left them outside because they involve many factors we need to consider together, such as how we use SAML, how we model accounts, and how authorization works.

This post organizes those factors in general terms, apart from any specific product. Here is the conclusion first: the difficulty does not lie in any single technology. It lies in how three things tangle inside a single login: authentication, which confirms who the user is; authorization, which decides what the user may do in which tenant; and the policies each tenant sets. So before choosing technology, decide how to model accounts and which layers guard tenant boundaries. Decide who owns each of them at the same time.

This post targets people who design authentication or authorization for multi-tenant SaaS, and people about to carve out an authentication platform. It does not explain specifications, compare IDaaS products, or describe the design of a specific product. For specification details, see the related posts and references.

Note that this post reflects my personal views, not those of my employer. The design examples describe generalized patterns, not the implementation of any specific product.

# Aligning the terms

First, let me define the terms this post uses.

| Term | Meaning in this post |
|---|---|
| Tenant | The unit of a company or organization that subscribes to the SaaS. Each tenant has its own data and settings |
| User | A person who logs in. Holds an email address, a password, and links to external IdPs (systems that manage identities and handle login) |
| Membership | The relationship between a user and a tenant: which tenant the user belongs to, and in what position |
| Role | The user's function within a tenant. It serves as a clue for deciding what the user may do |
| Session | The logged-in state. It remembers who logged in, when, and by which method |
| Tenant policy | Authentication rules a tenant sets, such as enforcing single sign-on, requiring multi-factor authentication, or limiting session lifetime |

```mermaid
flowchart LR
    U["User<br/>(one person)"]
    MA["Membership<br/>Admin in Tenant A"]
    MB["Membership<br/>Member in Tenant B"]
    TA["Tenant A<br/>Policy: SSO required"]
    TB["Tenant B<br/>Policy: password + MFA"]
    S["Session<br/>who, when, which method"]
    U --> MA --> TA
    U --> MB --> TB
    U -. "login" .-> S
```

If each user belongs to only one tenant, things stay simple. Logging in fixes the tenant, and it fixes the policy to follow.

The root of the difficulty is that one user can belong to several tenants. Examples include people who work across group companies, outside experts who support several client companies, and contractors. In that case, logging in settles who the user is. It does not settle which tenant the user entered as, or whether the user meets that tenant's policy. Five difficulties follow from this.

# Why multi-tenant authentication and authorization are hard

## 1. The account model shapes the design that follows

The first fork in the road is how to model accounts. You have two broad options.

| Model | What it is | Strengths | Pain points |
|---|---|---|---|
| Account per tenant | Create a separate account for each tenant, even for the same person | The account stays inside one tenant, which makes boundaries easy to draw | Users log in again every time they switch tenants. Issuing and managing accounts grows with the number of tenants |
| One account plus memberships | Represent a person with one account and hold tenant relationships as memberships | Moving across tenants feels smooth | You must keep checking "who the user is" and "whether the user may enter this tenant" separately |

Per-tenant accounts leave few paths for one tenant's data to leak into another. In exchange, they inconvenience people who belong to several tenants and add management work.

Splitting accounts from memberships improves the cross-tenant experience. In exchange, a successful login no longer justifies entering a tenant. You need to keep checking "who the user is" and "what the user may do in which tenant" separately, even after login.

A talk from Loglass compares three options for how to present per-tenant differences to users: a login page per tenant, an account per tenant, and one account that asks only for missing authentication. Its comparison covers tenant controls and the login experience, and also operational effort and IDaaS costs. The account model is a decision with that much reach.

Whichever model you choose, watch one thing. Responses must not let anyone tell whether a user "does not exist" or "does not belong to this tenant." If they can, outsiders can probe who belongs to a tenant. The OWASP Authentication Cheat Sheet also recommends responding to failed logins in a generic way.

## 2. The layers that guard tenant boundaries collide around login

More than one layer guards tenant boundaries.

| Layer | How it guards |
|---|---|
| Session | Bind each session to one tenant and compare it with the tenant the request targets |
| Application | On every operation, check that the user belongs to that tenant |
| Authorization | Within the tenant, decide whether the role allows the operation |
| Database | Use row-level access control (such as PostgreSQL Row Level Security) to hide other tenants' rows |

The more layers you stack, the less likely a gap in one layer turns into an incident. The database layer in particular stops leaks at the end, even when the application misses a check.

Around login, though, this stacking collides. At login time, the system does not yet know which tenant the user will enter as. For a user who belongs to several tenants, the login process needs to read users and memberships across tenants. If you apply tenant-scoped row-level access control to the user and membership tables, this read fails.

Yet if you remove access control from just those tables, you lose the database-layer guard for them. If you remove it, compensate in the application layer. For example, confine cross-tenant reads to the code around login. Then, on every login, check that the tenant exists and that the user belongs to it.

Decide which tables each layer guards together with the account model. Adding or removing layers later breaks the assumptions behind the queries and permissions you already wrote.

## 3. Crossing tenants puts sessions and policies out of step

Users who belong to several tenants switch between them. Here, the session model and per-tenant policies drift apart.

The first gap concerns how to split sessions. Separate sessions per tenant keep an event in one tenant from spreading to another. But logging in again for every switch frustrates users. Letting one session move between tenants feels smooth, but it leaves room to confuse which tenant the user currently acts as.

The second gap concerns per-tenant policies. One tenant requires single sign-on, while another asks for a password and multi-factor authentication. You must decide what happens when a user who logged in with a password moves to a tenant that requires single sign-on.

One answer: record how and when the user authenticated at each login. When the user switches tenants, compare that record with the destination tenant's policy, and ask only for the missing authentication. OpenID Connect expresses the authentication level the user met with `acr`, the methods used with `amr`, and the time of authentication with `auth_time`. RFC 9470 defines a flow in which the resource server responds that authentication falls short, and the client asks the authorization server to authenticate the user again. The Loglass talk mentioned above also chose to ask only for missing authentication through step-up authentication (RFC 9470).

```mermaid
flowchart LR
    A["Logged in to Tenant A<br/>with a password"] --> B{"Meets Tenant B's<br/>policy?"}
    B -- "yes" --> C["Continue"]
    B -- "missing" --> D["Ask only for what is missing<br/>(e.g., SSO with B's IdP)"]
    D --> E["Add to the<br/>authentication record"]
    E --> C
```

If I designed this from scratch today, I would start from the following shape.

- Place one central IdP that handles login, and have each product receive login results from it
- Use OpenID Connect for internal handoffs, and limit SAML to the entry point that connects to customers' IdPs
- Hold users and memberships separately, and keep sessions per tenant
- Scope each token to a single tenant, and have the server check membership every time
- When a user switches tenants, compare the authentication record with the destination's policy and ask only for what is missing

This applies to a design from scratch, though. I would not try to move a running system to this shape in one step. As I said in the talk, we first carve out authentication without changing its behavior (the lift), and decide later whether to redesign it.

## 4. The line between authentication and authorization blurs

In multi-tenant SaaS, authorization data seeps into authentication decisions. Consider requirements like these.

- Change session lifetime by role
- Require multi-factor authentication only for admin roles
- Enforce single sign-on through tenant settings

Each concerns "how to handle login," so it looks like an authentication decision. Yet the inputs to that decision, such as roles and tenant settings, often live on the authorization side or in each product. When you carve out an authentication platform, where you place these inputs changes the design.

| Placement | What it is | Strengths | Watch out for |
|---|---|---|---|
| The authentication platform holds them | Copy the settings the decision needs into the authentication platform | The decision stays inside the authentication platform | The copy duplicates the owner's data and drifts |
| Ask the owner | Ask the owner of roles and settings for just the decision inputs | The single source of truth stays with the owner | You must define behavior for when the owner is down |
| Delegate to a policy engine | Move decision rules outside, and have the authentication platform follow the result | You can change rules in one place | One more system to run and learn |

If you fetch inputs from elsewhere, decide up front which way to fall when the fetch fails. When policy inputs are unavailable, I would default to not letting the login through (fail closed). Still, an authentication outage affects every product. You also need caching and default policies to reduce how often login stops.

## 5. Ownership gets stuck before technology does

The four difficulties above tend to stall on ownership before technology choice.

- In many SaaS products, single sign-on is also a feature you sell, tied to pricing plans and contracts
- The account model reaches into invitations, user management screens, and how you count users
- Authorization is the business rules of each product
- Sessions underpin the login experience and security of every product

Each of these often already has an owner. If you draw only technical boundaries when carving out an authentication platform, you leave features without owners, or features that several teams change at once.

We made carving out the features centered on session management our starting line. We left SAML and multi-tenant authentication outside for now. The difficulties in this post generalize and rearrange the "factors to consider together" that I gave as the reason. Decide where to cut and who owns it, together. I consider this the most important point in multi-tenant authentication and authorization.

# What to decide first

Before choosing technology, have your team answer the following questions.

1. Can one user belong to several tenants? If so, does the user get one account, or one per tenant?
2. What data does login read across tenants? Which layer guards it?
3. Do you split sessions per tenant? What do you recheck when a user switches tenants?
4. Who owns per-tenant policies (single sign-on, multi-factor authentication, session lifetime), and which component checks them?
5. When policy inputs are unavailable, do you let the login through or stop it?
6. Which team owns authentication, accounts, authorization, and single sign-on, respectively?

Any question you cannot answer marks a gap in your design and your organization.

# Summary

- The difficulty of multi-tenant authentication and authorization does not lie in individual technologies. It lies in how authentication, authorization, and per-tenant policies tangle inside a single login.
- The root is that one user can belong to several tenants. The account model affects the design that follows.
- Stack layers to guard tenant boundaries. Around login, though, the database layer collides with cross-tenant reads, so decide how to compensate up front.
- When users cross tenants, record how and when they authenticated, and ask only for what the destination policy still requires.
- Where you place policy inputs draws the line between authentication and authorization. Also decide which way to fall when the inputs are unavailable.
- Decide where to cut and who owns it, together.

# Related Posts

- [What is Authorization? Mapping AuthN, AuthZ, and IAM Subdomains](/posts/authorization-domain-iam-subdomains/)
- [How Much Authorization Platform Do You Need? Scope, Ownership, and Decision Axes](/posts/authorization-platform-scope-stages/)
- [What Are Authorization Architectures and Models? PEP/PDP, RBAC/ABAC/ReBAC, and Choosing a Policy Engine](/posts/authorization-architecture-models-engines/)
- [Which OAuth Standards Does an Authorization Platform Need? A Map of Delegation, Tokens, and Continuous Evaluation](/posts/oauth-standards-map-authorization-platform/)
- [Summary of OpenID Connect 1.0 Specifications](/posts/openid-connect-1-0-spec-summary/)
- [SAML 2.0 Explained: How SSO and Federated Identity Work](/posts/saml-2-0-spec-summary/)
- [Session-based and Token-based Authentication Methods](/posts/session-token-authentication/)
- [About Row Level Security (RLS) in PostgreSQL](/posts/postgresql-row-level-security/)
- [Building Multi-Tenant SaaS Architecture - Principles, Best Practices, AWS Architecture Patterns](/posts/building-multitenant-saas-architecture/)

# References

- [tech.smarthr.jp - 認証がプロダクトの足かせにならない世界へ —— 認証・認可基盤ユニットの発足と挑戦 (Japanese)](https://tech.smarthr.jp/entry/2026/08/12/102806)
- [connpass - マルチプロダクト基盤の立ち上げとどう向き合ってきたか (Japanese)](https://loglass-tech.connpass.com/event/408330/)
- [Speaker Deck - ログラスのマルチプロダクトを支える認証基盤 〜テナントごとに異なる統制とどう向き合うか〜 (Japanese)](https://speakerdeck.com/dada4386/loglass-multi-tenant-auth-step-up)
- [RFC 9470: OAuth 2.0 Step Up Authentication Challenge Protocol](https://www.rfc-editor.org/rfc/rfc9470)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [RFC 8176: Authentication Method Reference Values](https://www.rfc-editor.org/rfc/rfc8176)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
