# Privacy Policy

**Product**: novel-timeline
**Provider**: Seo Ilseon
**Effective date**: 2026-12-18

novel-timeline is designed with user privacy as a first-class concern. **Your manuscripts and project data stay on your own device and are never transmitted to the Provider's servers.**

> **Controlling version**: In case of any discrepancy between this English text and the Korean translation ([privacy.md](./privacy.md)), **this English text prevails**.

---

## 1. Core principle — "your data stays on your device"

- All project data you create — manuscripts, characters, events, foreshadowing, relationship graphs, reference material — is stored **exclusively on your local device** (desktop filesystem or the browser's IndexedDB).
- The Provider has **no access to this data, does not receive it, and does not analyze it**.
- AI features (writing assistance, consistency checks) call the AI provider (Anthropic / OpenAI / Google) **directly** using the API key you provisioned yourself (Bring-Your-Own-Key). The Provider's servers are **not** in the request path.

## 2. Information we collect

**Starting with v1.0.1, novel-timeline is free, and the Provider does not collect personal information through the application.** Billing and license-validation features have been removed.

### 2.1 New-version check
To show the new-version notice, the app **queries GitHub directly for the latest release information** once a day. This request does not pass through the Provider's servers; technical request data (such as your IP address) is handled under GitHub's privacy policy.

### 2.2 What the application does NOT collect
The following is **never collected**:

- The content of manuscripts, notes, footnotes, or project settings you create
- The content of images or files you attach
- Your IP address (no server-side logging by the Provider)
- Device identifiers (device ID, MAC address)
- Behavioral analytics, advertising identifiers, tracking cookies

## 3. Third-party services

| Service | Role | Privacy policy |
|---|---|---|
| GitHub | Product distribution (Releases), public documentation, new-version check | https://docs.github.com/site-policy |
| Anthropic / OpenAI / Google (the AI provider you choose) | Called **directly** from your machine with your own API key. The Provider does not relay these calls. | Each provider's policy |

## 4. Your rights (GDPR / Korean PIPA)

You have the following rights with respect to your personal data:

- **Right of access**
- **Right to rectification and erasure**
- **Right to restrict processing**
- **Right to data portability**
- **Right to object**
- **Right to withdraw consent** (for consent-based processing)

Requests can be made via email to `askNovelTimeline@gmail.com`. We will respond within **10 business days** of receipt.

## 5. Security measures

- New-version check traffic is encrypted via **HTTPS (TLS)**.
- Because your manuscripts stay local, **your device's own security** (OS login password, full-disk encryption) is the primary protection. Regular backups are strongly recommended.

## 6. Children's privacy

novel-timeline is not directed to children under 14. We do not knowingly collect personal information from children in this age group; if we become aware that we have, we will delete it promptly.

## 7. International transfers

Because the Provider does not collect your personal information, the Provider does not transfer it abroad. New-version check requests are handled by GitHub (United States) under its own privacy policy.

## 8. Changes to this policy

This policy may be updated to reflect legal changes or product changes. Updates are announced via **GitHub Releases** and the application's **Settings → About** section.

## 9. Contact — Data Controller

- Data Controller: Seo Ilseon
- Email: `askNovelTimeline@gmail.com`
- Correspondence languages: Korean, English

---

*Last updated: 2026-12-18*
