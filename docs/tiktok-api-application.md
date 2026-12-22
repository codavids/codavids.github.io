# TikTok Developer Application — Ready-to-Copy Answers

Use the texts below when completing the TikTok Developer application form. Copy each block exactly as written; do not shorten the long description unless the form enforces a tight character limit, in which case use the short fallback version.

Before submitting:

- Replace the placeholder website/contact references with the real public URL once hosting is live (see [README](../README.md)).
- Contact channel is GitHub: profile https://github.com/codavids and issues https://github.com/codavids/codavids.github.io/issues (no personal email is published).
- Do not invent client names, metrics, awards or team members.

---

## 1. Long description

**Form field:** "In English, please describe how you plan to use TikTok data and/or APIs. Please be descriptive."

Copy everything inside the block below verbatim:

```text
Codavids is a Colombia-based, LATAM-focused marketing and content operations company. We provide Campaign Management, Creative Management, Audience Management and Account Management for brands in Technology, Travel, Services, eCommerce, Automotive and Entertainment. We are building an internal content publishing platform for our team and our clients to prepare, review and publish short-form video content on the TikTok accounts they own.

We plan to use TikTok's official APIs as follows:
- Login Kit (OAuth 2.0): account owners voluntarily connect their own TikTok account and can revoke access at any time. We request only the scopes needed for the actions they choose: user.info.basic (to show the connected account), video.publish (Direct Post) and video.upload (upload as draft).
- Content Posting API - Direct Post: for each video, our platform first calls Query Creator Info and shows the user the target account, the available privacy levels and the interaction settings returned by TikTok. The user chooses the privacy level and explicitly confirms the caption, cover frame and settings before we initialize and upload the video. We never publish without that explicit approval.
- Content Posting API - Upload as Draft (video.upload): when the user prefers to finish editing inside TikTok, we upload the video to their inbox and they complete and publish it in the TikTok app.

We do not scrape TikTok, use unofficial APIs or automation, create fake accounts, or sell or share TikTok data. We only store the OAuth tokens, open_id, basic display information and the video/caption metadata required to perform the actions requested by the account owner. Tokens are stored securely on our servers, used only on behalf of the authorizing user, and deleted when access is revoked or the account is disconnected.

Our initial volume will be low: our own accounts and a small number of pilot client accounts in LATAM, within TikTok's rate limits. We will comply with the TikTok Developer Terms of Service, the Content Sharing Guidelines and the Content Posting API requirements, and we will request the Content Posting API audit before publishing content with the privacy level chosen by the user.
```

---

## 2. Short fallback version

Use this only if the long description does not fit the form's character limit. Copy everything inside the block below verbatim:

```text
Codavids is a Colombia-based, LATAM-focused marketing and content operations company providing Campaign, Creative, Audience and Account Management for brands in Technology, Travel, Services, eCommerce, Automotive and Entertainment. We are building an internal platform where our team and clients prepare, review and publish short-form videos only to TikTok accounts they own.

We use Login Kit so account owners voluntarily authorize us with only user.info.basic, video.publish and video.upload scopes and can revoke access at any time. For Direct Post, we first call Query Creator Info, display the target account, privacy levels and interaction settings returned by TikTok, and require the user to choose the privacy level and explicitly approve the caption and settings before we upload. For Upload as Draft, the video goes to the user's TikTok inbox and they finish posting it in the app.

We do not scrape TikTok or use unofficial APIs, create fake accounts, or post without explicit user consent. We store only the OAuth tokens, open_id and video metadata needed to perform the user's requests, securely on our servers, and delete them on revocation. Initial volume is low (our accounts and pilot clients in LATAM), within TikTok's rate limits. We will comply with the TikTok Developer Terms, Content Sharing Guidelines and Content Posting API requirements.
```

---

## 3. Other form fields

| Form field | Value to enter |
| --- | --- |
| Company Name | Codavids |
| Company Website | https://codavids.github.io/ |
| Primary Developer Location | Colombia |
| Services (4) | Campaign Management, Creative Management, Audience Management, Accounts |
| Verticals (6) | Technology, Travel, Service, eCommerce, Automotive, Entertainment |
| Region served | LATAM |
| Estimated yearly revenue from TikTok | 5,000 USD |
| Top 5 mutual clients | See warning below — do NOT invent names |

### Top 5 mutual clients — warning

**Do NOT invent client names or logos.** If the form requires an entry and David does not have real mutual clients to list, use honest wording such as:

```text
N/A — currently operating our own and pilot client accounts in LATAM.
```

Replace this line only with real mutual client names if David actually has them and they have agreed to be named.

---

## 4. Before clicking submit

- [x] Site is live at https://codavids.github.io/ and all pages load (Home, TikTok Integration, Privacy Policy, Terms of Service).
- [x] Contact channel is GitHub (profile/issues) and is published on every page.
- [ ] Privacy Policy and Terms of Service are publicly reachable from the footer on every page.
- [ ] In the TikTok Developer Portal enter Company Website https://codavids.github.io/.
- [ ] Scopes in the portal match the site: `user.info.basic`, `video.publish`, `video.upload`.
- [ ] No placeholder text or fake names remain in the submitted answers.
