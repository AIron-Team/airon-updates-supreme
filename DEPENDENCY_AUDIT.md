# Dependency Audit Report

**Generated:** 2026-01-06
**Project:** airon-updates-supreme (TypeScript Monorepo)

---

## Executive Summary

| Category | Status | Count |
|----------|--------|-------|
| Security Vulnerabilities | ⚠️ Moderate | 1 |
| Outdated Packages | 📦 Updates Available | 17 |
| Unnecessary Bloat | 🧹 Removable | 2 |

---

## 1. Security Vulnerabilities

### Moderate: esbuild (<=0.24.2)

**Advisory:** [GHSA-67mh-4wv8-2f99](https://github.com/advisories/GHSA-67mh-4wv8-2f99)

**Issue:** esbuild enables any website to send any requests to the development server and read the response.

**Dependency Path:**
```
packages/db > drizzle-kit > @esbuild-kit/esm-loader > @esbuild-kit/core-utils > esbuild
```

**Patched Version:** >=0.25.0

**Recommendation:** This is a transitive dependency through `drizzle-kit`. The vulnerability only affects development environments. Monitor `drizzle-kit` for updates that resolve this dependency chain. Since `drizzle-kit` is a dev dependency used only for database migrations, the risk is limited.

---

## 2. Outdated Packages

### Critical Updates (Security/Major Features)

| Package | Current | Latest | Location | Priority |
|---------|---------|--------|----------|----------|
| `zod` | 4.1.13 | 4.3.5 | catalog | High |
| `better-auth` | ^1.4.5 | 1.4.10 | catalog | High |
| `react` / `react-dom` | 19.1.2 | 19.2.3 | web | Medium |

### Major Version Updates (Breaking Changes Possible)

| Package | Current | Latest | Location |
|---------|---------|--------|----------|
| `vite` | ^6.2.2 | 7.3.0 | web |
| `@vitejs/plugin-react` | ^4.3.4 | 5.1.2 | web |
| `@types/node` | ^22.13.11 | 25.0.3 | root, server, web |

### Minor/Patch Updates (Safe to Update)

| Package | Current | Latest | Location |
|---------|---------|--------|----------|
| `turbo` | ^2.5.4 | 2.7.3 | root |
| `@tanstack/react-router` | ^1.114.25 | 1.145.7 | web |
| `@tanstack/react-router-devtools` | ^1.114.27 | 1.145.7 | web |
| `@tanstack/router-plugin` | ^1.114.27 | 1.145.7 | web |
| `@tanstack/react-form` | ^1.12.3 | 1.27.7 | web |
| `@tanstack/react-query` | ^5.85.5 | 5.90.16 | web |
| `@tanstack/react-query-devtools` | ^5.85.5 | 5.91.2 | web |
| `lucide-react` | ^0.473.0 | 0.562.0 | web |
| `@types/react` | ~19.1.10 | 19.2.7 | web |

---

## 3. Unnecessary Bloat

### 3.1 `@hookform/resolvers` - REMOVE

**Location:** `apps/web/package.json`

**Issue:** This package is not used anywhere in the codebase. It's a resolver library for `react-hook-form`, but the project uses `@tanstack/react-form` for forms instead.

**Evidence:**
- No imports found for `@hookform/resolvers` or `react-hook-form`
- Forms (`sign-in-form.tsx`, `sign-up-form.tsx`) use `@tanstack/react-form`

**Action:**
```bash
pnpm remove @hookform/resolvers -F web
```

### 3.2 `postcss` - REMOVE

**Location:** `apps/web/package.json`

**Issue:** PostCSS is listed as a dev dependency but is not needed. TailwindCSS v4 with `@tailwindcss/vite` plugin handles CSS transformation directly without requiring PostCSS.

**Evidence:**
- No `postcss.config.js` or `postcss.config.mjs` files found
- TailwindCSS v4 uses native CSS via Vite plugin

**Action:**
```bash
pnpm remove postcss -F web
```

---

## 4. Recommended Actions

### Immediate (High Priority)

1. **Remove unused dependencies:**
   ```bash
   pnpm remove @hookform/resolvers postcss -F web
   ```

2. **Update catalog versions in `pnpm-workspace.yaml`:**
   ```yaml
   catalog:
     better-auth: ^1.4.10
     dotenv: ^17.2.2
     zod: ^4.3.5
   ```

3. **Update safe minor/patch versions:**
   ```bash
   pnpm update -r
   ```

### Short-Term (Medium Priority)

4. **Update React ecosystem:**
   ```bash
   pnpm update react react-dom @types/react @types/react-dom -F web
   ```

5. **Update TanStack packages:**
   ```bash
   pnpm update @tanstack/react-router @tanstack/react-router-devtools @tanstack/router-plugin @tanstack/react-form @tanstack/react-query @tanstack/react-query-devtools -F web
   ```

### Evaluate (Requires Testing)

6. **Major version updates (may have breaking changes):**
   - `vite` 6.x → 7.x - Review [Vite 7 migration guide](https://vitejs.dev/guide/migration)
   - `@vitejs/plugin-react` 4.x → 5.x
   - `@types/node` 22.x → 25.x

---

## 5. Dependency Health Metrics

| Metric | Value |
|--------|-------|
| Total Dependencies | 364 packages |
| node_modules Size | 357 MB |
| Direct Dependencies | ~30 packages |
| Workspace Packages | 5 |
| Catalog Entries | 3 |

---

## 6. Additional Recommendations

### Consider for Future

1. **Consolidate form handling:** The project has both `@hookform/resolvers` (unused) and `@tanstack/react-form`. After removing the unused package, consider standardizing on TanStack Form across all forms.

2. **Pin React version:** React is currently pinned to `19.1.2` without a caret. Consider using `^19.1.2` for minor updates or keep pinned if stability is critical.

3. **Monitor drizzle-kit:** The esbuild vulnerability is transitive through drizzle-kit. Check periodically for updates that resolve this.

4. **Consider `pnpm dedupe`:** Run after updates to reduce duplicate packages:
   ```bash
   pnpm dedupe
   ```

---

*This audit was performed using pnpm audit, pnpm outdated, and static code analysis.*
