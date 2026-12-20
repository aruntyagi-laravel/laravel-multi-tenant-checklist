# Laravel Multi-Tenant SaaS Checklist

A practical checklist I use before starting a multi-tenant SaaS in Laravel. Copy it into your project board and tick items off.

## 1. Tenancy model
- [ ] Single database with `tenant_id` on every tenant table
- [ ] Or one database per tenant (stronger isolation, harder migrations)
- [ ] Decide how tenants are identified: subdomain, custom domain or path

## 2. Data isolation
- [ ] Global scope that adds `where tenant_id = ?` automatically
- [ ] Tests that prove tenant A can never read tenant B's records
- [ ] Tenant-aware file storage paths (`tenants/{id}/...`)
- [ ] Cache keys prefixed with tenant id

## 3. Migrations and seeding
- [ ] Command to run migrations across all tenant databases
- [ ] Default roles and settings seeded for each new tenant

## 4. Queues and scheduler
- [ ] Every job carries the tenant id and restores tenant context
- [ ] Scheduled tasks loop through active tenants safely

## 5. Billing and plans
- [ ] Plans with limits (users, storage, features)
- [ ] Feature flags per plan (e.g. Laravel Pennant)
- [ ] Grace period and read-only mode for unpaid tenants

## 6. Operations
- [ ] Per-tenant backups and restore
- [ ] Super-admin panel to impersonate and support tenants
- [ ] Usage metrics per tenant

---

Maintained by **Arun Tyagi**, Laravel developer in Noida, India. I build multi-tenant SaaS products for startups in India, Dubai and the USA.

- Multi-tenant Laravel development: https://aruntyagi.com/multi-tenant-laravel-development
- Laravel SaaS development: https://aruntyagi.com/laravel-saas-development
- Website: https://aruntyagi.com/
