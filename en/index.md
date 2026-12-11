---
layout: default
---

<style>
  body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans KR", sans-serif; }
  .policy-header { text-align: center; padding: 2rem 0 1.5rem; border-bottom: 2px solid #2DB4A8; margin-bottom: 2rem; }
  .policy-header h1 { font-size: 1.8rem; color: #155f5b; margin-bottom: 0.4rem; }
  .policy-header .date { color: #6b7280; font-size: 0.95rem; }
  .section { margin-bottom: 2rem; }
  .section h2 { font-size: 1.1rem; font-weight: 700; color: #155f5b; border-left: 4px solid #2DB4A8; padding-left: 0.75rem; margin-bottom: 1rem; }
  table { width: 100%; border-collapse: collapse; margin: 0.75rem 0; font-size: 0.92rem; }
  th { background: #e6f7f6; color: #155f5b; font-weight: 600; padding: 0.6rem 0.8rem; border: 1px solid #b2e0dd; text-align: left; }
  td { padding: 0.6rem 0.8rem; border: 1px solid #d1d5db; vertical-align: top; }
  tr:nth-child(even) td { background: #f9fefe; }
  .badge { display: inline-block; padding: 0.2rem 0.5rem; border-radius: 4px; font-size: 0.8rem; font-weight: 600; }
  .badge-required { background: #fef2f2; color: #b91c1c; }
  .badge-optional { background: #f0fdf4; color: #166534; }
  ul { padding-left: 1.4rem; }
  li { margin-bottom: 0.4rem; line-height: 1.6; }
  .contact-box { background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 8px; padding: 1rem 1.2rem; margin-top: 0.5rem; }
  .contact-box p { margin: 0.2rem 0; font-size: 0.95rem; }
  .note { color: #6b7280; font-size: 0.88rem; margin-top: 0.4rem; }
</style>

<div class="policy-header">
  <h1>Privacy Policy</h1>
  <p>남았니 (Namanni)</p>
  <p class="date">Effective: December 12, 2026 · Last revised: December 12, 2026</p>
  <p class="note">This revision takes effect immediately on its publication date (December 12, 2026), without the 7-day advance notice described in Section 9. Previous versions: <a href="https://github.com/jwkimhasnotgone/namanni-legal/blob/88f2762/en/index.md">revised August 18, 2026</a> (applied until now) · <a href="https://github.com/jwkimhasnotgone/namanni-legal/blob/5852959/en/index.md">the revision scheduled for December 21, 2026</a> (included in and taking effect with this revision). Main changes: added the sign-in restore key, added list sharing (Share a list) and who can see shared data, added processors for cross-border transfer (Anthropic, GitHub), stated the backup retention period, listed access records.</p>
  <p class="note"><a href="../">한국어 (Korean original)</a> — in case of any discrepancy, the Korean version prevails.</p>
</div>

<div class="section">
<h2>1. Personal Information We Collect</h2>
<table>
  <thead>
    <tr><th>Item</th><th>Required?</th><th>Purpose</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Device identifiers (FCM token, app-generated device UUID)</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Delivering push notifications, preventing duplicate device logins</td>
    </tr>
    <tr>
      <td>Names of household items you register (entered by you)</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Stock tracking, composing notification content</td>
    </tr>
    <tr>
      <td>User identifier (UUID)</td>
      <td><span class="badge badge-required">Required</span> <span class="note">auto-generated</span></td>
      <td>Providing the service, storing your data</td>
    </tr>
    <tr>
      <td>Email address</td>
      <td><span class="badge badge-optional">Optional</span></td>
      <td>Account recovery, sign-in</td>
    </tr>
    <tr>
      <td>Sign-in restore key (public key, key ID, creation and last-use time) <span class="note">created automatically on Android when you link an email account</span></td>
      <td><span class="badge badge-optional">Optional</span> <span class="note">when you link an email</span></td>
      <td>Automatically restoring your sign-in when you move to a new Android device</td>
    </tr>
    <tr>
      <td>List sharing relationships (user identifiers of the list owner and members, join time) and invitation records (hash of the invitation link, expiry and use time, identifier of the person who used it)</td>
      <td><span class="badge badge-optional">Optional</span> <span class="note">when you share a list</span></td>
      <td>Viewing and answering the inviter's list together</td>
    </tr>
    <tr>
      <td>Responder on a shared list (for each answer, the user identifier of the member who answered)</td>
      <td><span class="badge badge-optional">Optional</span> <span class="note">when you share a list</span></td>
      <td>Telling who answered, the list owner's data export</td>
    </tr>
    <tr>
      <td>App usage data (answer patterns, screen usage records)</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Predicting when items run out, personalizing the service</td>
    </tr>
    <tr>
      <td>Notification settings (notification time slots, quiet hours)</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Deciding when to send notifications</td>
    </tr>
    <tr>
      <td>Device and app information (manufacturer, OS version, app version)</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Diagnosing notification delivery, responding to errors</td>
    </tr>
    <tr>
      <td>Access records (IP address, access time, device/browser information)</td>
      <td><span class="badge badge-required">Required</span> <span class="note">auto-generated</span></td>
      <td>Keeping you signed in, detecting abnormal (automated) use</td>
    </tr>
    <tr>
      <td>Error and diagnostic records</td>
      <td><span class="badge badge-required">Required</span></td>
      <td>Incident response, service quality improvement</td>
    </tr>
  </tbody>
</table>
<p class="note">The private part of the sign-in restore key and your user identifier (UUID) are kept by Google Play services on your device, not on our server. They move to a new device only through a backup end-to-end encrypted with your device's screen lock, or a direct device-to-device transfer (Google cannot read them). Our server stores only the public key and key ID.</p>
</div>

<div class="section">
<h2>2. Retention and Use Period</h2>
<ul>
  <li><strong>Registered accounts:</strong> retained until account deletion, then destroyed immediately (for backup copies, see "Backups" below)</li>
  <li><strong>Guests (no account):</strong> local access is lost when the app is deleted. Server data is automatically deleted 180 days after the last use. For a shared list, use of that list by its members also counts as use.</li>
  <li><strong>Sign-in restore key:</strong> retained until account deletion. We also try to delete it when you sign out, but keys left behind (for example, after deleting the app or changing devices) are deleted when you delete your account.</li>
  <li><strong>List sharing:</strong> if the list owner deletes their account, the list and its answers are all deleted and members can no longer see them. If a member deletes their account, their membership record is deleted; the answers they left stay as the list's learning history, but the responder identifier is removed.</li>
  <li><strong>Activity logs:</strong> retained for 30 days, then automatically deleted</li>
  <li><strong>Backups:</strong> for disaster recovery, the entire server database is backed up in encrypted form once a day, and each backup is kept for at most 14 days before being deleted on rotation. Deleted data, including data of deleted accounts, remains in backups for at most 14 days and is then deleted; in the meantime it is not used for any purpose other than disaster recovery.</li>
</ul>
</div>

<div class="section">
<h2>3. Destruction Procedure and Method</h2>
<ul>
  <li><strong>Procedure:</strong> personal information is destroyed without delay in accordance with internal policy once the retention period expires or the purpose of processing is fulfilled.</li>
  <li><strong>Method:</strong> electronic files are permanently deleted in a non-recoverable manner; paper documents are shredded or incinerated.</li>
</ul>
</div>

<div class="section">
<h2>4. Provision to Third Parties</h2>
<p>We do not provide personal information to third parties.</p>
<p class="note">If you share a list, the people you invite and who join can see the item names, how much is left, and the answer history of that list. Other information, such as email addresses and notification settings, is not visible to each other.</p>
</div>

<div class="section">
<h2>5. Cross-Border Transfer of Personal Information</h2>
<p>We entrust the following processors with personal information in order to provide the service.</p>
<table>
  <thead>
    <tr><th>Processor</th><th>Entrusted work</th><th>Transferred items</th><th>Retention</th><th>Location</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Supabase Inc.</td>
      <td>Database hosting</td>
      <td>UUID, email, item names, answer data, list sharing relationships and invitation records, sign-in restore key (public key), device identifiers, device/app info, access records, diagnostic records</td>
      <td>Until account deletion or data deletion</td>
      <td>United States</td>
    </tr>
    <tr>
      <td>Google LLC (Firebase)</td>
      <td>Push notification delivery</td>
      <td>FCM token, notification content (including registered item names), notification response auth token</td>
      <td>Until token renewal or deletion</td>
      <td>United States</td>
    </tr>
    <tr>
      <td>Functional Software, Inc. (Sentry)</td>
      <td>App error and performance diagnostics</td>
      <td>Error details (stack traces), app version, device model, OS version</td>
      <td>Per Sentry's retention policy</td>
      <td>United States</td>
    </tr>
    <tr>
      <td>Apple Inc. (APNs)</td>
      <td>Push notification delivery (iOS devices)</td>
      <td>Device push token, notification content (including registered item names)</td>
      <td>Until delivery is complete</td>
      <td>United States</td>
    </tr>
    <tr>
      <td>Anthropic, PBC</td>
      <td>Operations analysis support (AI tools for service operations, statistical analysis, and support for answering inquiries)</td>
      <td>User identifier (UUID), answer and usage records (including registered item names), access records, inquiry content (including the sender's email address)</td>
      <td>Per Anthropic's retention policy</td>
      <td>United States</td>
    </tr>
    <tr>
      <td>GitHub, Inc.</td>
      <td>Storage of encrypted backups</td>
      <td>Entire server database (stored only in encrypted form; GitHub cannot read the contents)</td>
      <td>At most 14 days</td>
      <td>United States</td>
    </tr>
  </tbody>
</table>
<p class="note">The app does not send your account identifier (UUID) or email together with error diagnostics. However, Sentry assigns its own installation identifier for error aggregation, and related information may appear in error message bodies.</p>
<p class="note">For operations analysis we use aggregate statistics first; account-level records are handled only when needed to detect abnormal use, respond to incidents, or answer inquiries.</p>
<p class="note">You may refuse consent to the cross-border transfer; if you refuse, push notifications and cloud sync features will not be available.</p>
</div>

<div class="section">
<h2>6. Your Rights and How to Exercise Them</h2>
<ul>
  <li>App Settings → <strong>"Export my data"</strong> lets you download your collected data in JSON format.</li>
  <li>App Settings → <strong>"Delete data"</strong> or <strong>"Delete account"</strong> immediately deletes your account and stored data (registered items, answer history, notification settings, account information).</li>
  <li>Contact: <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a></li>
</ul>
<p class="note">Device tokens held by push providers (Google, Apple) and error records held by the diagnostics provider (Sentry) expire and are deleted separately, according to each provider's retention policy. Data remaining in encrypted backups is deleted after at most 14 days, as described in Section 2.</p>
</div>

<div class="section">
<h2>7. Requesting Account and Data Deletion</h2>
<p>You can request deletion even without the app installed:</p>
<ul>
  <li><strong>Delete in the app:</strong> Settings → "Delete data" or "Delete account" (processed immediately)</li>
  <li><strong>Request by email:</strong> send the email address you signed up with to <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a>; we will process the request after verifying your identity.</li>
</ul>
<p class="note">Data deleted: account information (email, identifier), registered items, answer history, notification settings, device identifiers, activity logs, and, when you delete your account, the sign-in restore key, list sharing relationships and invitation records. Processing period: within 30 days of receiving the request (in-app deletion is immediate). Copies in encrypted backups are deleted at most 14 days after deletion.</p>
</div>

<div class="section">
<h2>8. Data Protection Officer</h2>
<div class="contact-box">
  <p><strong>Name:</strong> Jaewoong Kim (김재웅)</p>
  <p><strong>Email:</strong> <a href="mailto:namanni.legal@gmail.com">namanni.legal@gmail.com</a></p>
</div>
</div>

<div class="section">
<h2>9. Changes to This Policy</h2>
<p>This policy applies from its effective date. If the policy changes due to laws or service changes, we will announce the changes in the app at least 7 days before they take effect.</p>
</div>
