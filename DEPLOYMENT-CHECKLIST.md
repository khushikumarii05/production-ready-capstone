# Deployment checklist

## Before deploy
- [ ] `npm install` completes successfully on the host
- [ ] `npm run check` passes
- [ ] `npm test` passes
- [ ] `NODE_ENV=production` is configured
- [ ] No secrets or `.env` files are committed
- [ ] SQLite database path is on persistent writable storage
- [ ] HTTPS is enabled
- [ ] Production CORS/origin policy is reviewed if frontend is hosted separately

## After deploy
- [ ] `GET /api/health` returns a healthy response
- [ ] Internship list loads without console errors
- [ ] Search and domain filters work
- [ ] Invalid application data is rejected by the server
- [ ] Valid test application is saved
- [ ] Rate-limit behavior is verified
- [ ] Logs contain no applicant personal data
- [ ] Backups and restore process are documented
- [ ] Privacy notice and data-retention policy are published

## Important
A successful GitHub upload is not the same as a live deployment. The app must be deployed to a Node.js host with persistent storage before a live application URL can be submitted.
