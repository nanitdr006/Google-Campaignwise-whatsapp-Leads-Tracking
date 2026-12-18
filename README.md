# Google-Campaignwise-whatsapp-Leads-Tracking

Campaign-wise WhatsApp messages for Google Ads landing pages, with WhatsApp clicks tracked as Google Ads conversions.

When a visitor arrives from a Google Ads campaign and clicks the WhatsApp button, WhatsApp opens with a message written for that campaign. Every message is worded differently, so the sales team can tell which campaign brought the lead. Each click also sends a `whatsapp_click` event to Google Tag Manager, which fires the Google Ads conversion.

## Files

| File | What it is |
| --- | --- |
| [`template/whatsapp-campaign-script-TEMPLATE.html`](template/whatsapp-campaign-script-TEMPLATE.html) | Universal script for any new client. Works with normal WhatsApp links, the Interakt widget and the AiSensy widget. |
| [`clients/svs-gold/whatsapp-script.html`](clients/svs-gold/whatsapp-script.html) | SVS Gold (info.svsgold.com, Interakt widget). Live. |
| [`clients/svs-gold/whatsapp-script-with-conversion-no-gtm.html`](clients/svs-gold/whatsapp-script-with-conversion-no-gtm.html) | SVS Gold alternative that sends the Google Ads conversion itself, for when there is no GTM access. Not in use. |
| [`clients/dhi-school/whatsapp-script.html`](clients/dhi-school/whatsapp-script.html) | Dhi School (info.dhischools.com, AiSensy widget). Ready, not yet installed. |

## How it works

1. Google Ads adds the campaign name to the page address as `utm_campaign=<campaign name>`.
2. The script reads it, picks the matching message (or the default), and remembers it for the visit.
3. When the WhatsApp button is clicked, WhatsApp opens with that message.
4. The click sends `whatsapp_click` (with `wa_campaign`) to the dataLayer for the GTM conversion tag.

Campaign names match while ignoring capitals, spaces and symbols such as `|`, `-` and `_`.

## Setting up a new client

1. **Collect:** landing page URL, WhatsApp number with country code (no `+`), exact Google Ads campaign names, page builder access, GTM Publish access, Google Ads access.
2. **Check the page:** View page source and search for `GTM-`, `swipepages`, `interakt`, `aisensy`, `api.whatsapp.com` / `wa.me`.
3. **Write messages:** one per campaign, each worded differently, plus a default. Avoid double quotes inside messages.
4. **Fill in the template:** edit only `WHATSAPP_NUMBER`, `DEFAULT_MESSAGE` and `campaignMap` in the EDIT HERE section. Every campaign line ends with a comma.
5. **Install in one place only:** GTM Custom HTML tag on All Pages (recommended), or the page builder's footer code (SwipePages: Settings > Custom Code > Body end). Installing twice counts every click twice.
6. **Google Ads:** Final URL suffix `utm_source=google&utm_medium=cpc&utm_campaign={_campaign}`, and in each campaign a custom parameter `campaign` = the campaign name.
7. **Test:** in an incognito window, open `https://<landing page>/?utm_campaign=<campaign name>`, click the WhatsApp button (and the chat button inside a widget), and check the message. Also test with no campaign, on desktop and mobile.
8. **Conversion:**
    - Google Ads: Goals > Conversions > New conversion action > Website > tick only the `AW-` Google Ads tag > Add a conversion action manually > **Use Google Tag Manager**. Category Contact, Count One, Primary action. Then Get started > Continue to create the tag in GTM.
    - GTM: trigger **Custom Event** `whatsapp_click`, All Custom Events. Attach it to the Google Ads Conversion Tracking tag. Make sure a Conversion Linker fires on All Pages.
    - Test in GTM Preview (`whatsapp_click` appears and the conversion tag fires), then Submit > Publish.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Old message (e.g. "Hi") still opens | Script not installed or not published. |
| Default message for every campaign | `utm_campaign` missing from the address: set up step 6. |
| Default message for one campaign | Name in `campaignMap` doesn't match the `utm_campaign` value. |
| Script stopped working after an edit | Missing comma or quote in `campaignMap`; check the browser console (F12). |
| Conversion tag doesn't fire | GTM trigger must be Custom Event `whatsapp_click`, not a click trigger. Widget buttons sit in iframes or open WhatsApp in code, so click triggers can't see them. |
| Clicks counted twice | Script installed in two places. |

On AiSensy pages, the script opens WhatsApp directly instead of AiSensy's redirect link, so AiSensy's dashboard doesn't count those widget clicks. Chats still arrive in AiSensy.

## Prompt for a new client (paste into Claude)

```text
I need campaign-wise WhatsApp messages and Google Ads conversion tracking for a client.

CLIENT DETAILS
- Client / brand name: [ ]
- Business type and what they sell: [ ]
- Landing page URL: [ ]
- Current WhatsApp link on the button (or the number): [ ]
- GTM container ID (if known): [ ]
- Do I have Publish access to this GTM? [Yes / No]
- Message language and tone: [ ]

GOOGLE ADS CAMPAIGN NAMES (copied exactly, one per line, or attach a screenshot)
[ ]

WHAT I NEED
1. Check the landing page: page builder, GTM ID, and how the WhatsApp button works.
2. Write one differently worded WhatsApp message per campaign, plus a default.
3. Fill in template/whatsapp-campaign-script-TEMPLATE.html from the repository
   nanitdr006/Google-Campaignwise-whatsapp-Leads-Tracking, adjusting it if the button works differently.
4. Test it on the live page (two campaigns + no campaign, desktop and mobile) and report the results.
5. Give step-by-step instructions for installing it, the Google Ads URL settings, testing,
   and the Google Ads conversion with the GTM trigger and tag for whatsapp_click.
6. Save the client's script in clients/<client-name>/ in the repository.
```
