CORONA SITE — NETLIFY DEPLOYMENT
================================

PUBLIC WEBSITE
- index.html, styles.css, assets/
- Customers see the storefront only. No admin links or license management controls are displayed publicly.

PRIVATE ADMIN
- Open /admin after deployment.
- Admin access is protected by a server-side password check and signed session token.
- Configure these Netlify environment variables before using it:
  ADMIN_PASSWORD = a long, unique admin password
  JWT_SECRET = a long random secret (at least 32 random bytes recommended)
- Netlify Blobs stores license records persistently. The admin functions require the @netlify/blobs dependency.

DEPLOY
1. Create a free Netlify account.
2. In Netlify choose Add new site -> Deploy manually (or drag the extracted folder to Netlify Drop).
3. For this full version, use a Git-connected deploy or Netlify CLI so Netlify installs package.json and deploys netlify/functions. A simple static drag-and-drop deploy may publish the pages but will NOT deploy/build the serverless functions or install dependencies.
4. In Site configuration -> Environment variables, add ADMIN_PASSWORD and JWT_SECRET.
5. Trigger a fresh deploy.
6. Open the generated *.netlify.app URL. Public store is at / and private admin is at /admin.

LICENSE MANAGEMENT
- Admin plans: Daily (24 hours), Monthly (30 days), Lifetime (no expiry).
- Keys are generated randomly and stored in Netlify Blobs.
- First successful activation binds the key to the supplied HWID. Same HWID can validate again; a different HWID is rejected.
- Reset HWID in admin clears the device binding so the license can be activated on another PC.
- Revoke permanently blocks the key.
- Verification endpoint: POST /api/verify-license
  JSON body: {"key":"CRN-XXXX-XXXX-XXXX","hwid":"stable-device-id"}
  Response: {"valid":true|false,"message":"...","plan":"daily|monthly|lifetime","expiresAt":"..."}

IMPORTANT
- The website admin and key database are functional after Netlify Functions, Blobs, and environment variables are deployed/configured.
- The existing Windows launcher must be integrated with /api/verify-license and must send a stable device identifier (HWID). This website package does not modify the launcher automatically.
- Protect your admin password and JWT_SECRET. Do not put either secret in HTML or JavaScript.
- Device identifiers are sensitive device-linked data; publish a privacy notice explaining collection and use before inviting customers.
- The email address on the public contact button is a placeholder (contact@corona.example); replace it with your real contact address.
