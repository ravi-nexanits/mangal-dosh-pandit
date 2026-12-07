# Analytics & Event Tracking

The site sends data to **Google Analytics 4 — `G-9M7MVF50P6`** using `gtag.js` (loaded at the top of `<head>` in `index.html`). There is no Google Tag Manager container.

All tracking code lives in `index.html`, in the `ANALYTICS` and `ENGAGEMENT EVENTS` sections of the main script. Every event is sent through one helper, `track(name, params)` (also available as `window.trackEvent`).

## Events

### Leads (mark these as Key events)

| Event | When it fires | Parameters |
|---|---|---|
| `call_click` | Any phone link is tapped (header, sticky bar, floating button, hero, CTAs, footer, popup, policy pages) | `link_location`, `page_name`, `link_text`, `phone_number` |
| `whatsapp_click` | Any WhatsApp link is tapped | `link_location`, `page_name`, `link_text` |
| `generate_lead` | Enquiry form passes validation and WhatsApp opens with the message | `form_name`, `puja_type`, `lead_channel` |
| `click_email` | An email link is clicked | `link_location`, `page_name`, `link_text` |

### Interest & intent

| Event | When it fires | Parameters |
|---|---|---|
| `page_view` | Every page change (the site switches pages with `#` links, so these are sent by the site router, including the first page) | `page_title`, `page_location`, `page_path` |
| `select_puja` | A link to a puja page is clicked (menu, puja cards, footer…) | `puja_name`, `link_location`, `page_name` |
| `cta_click` | A "Book Your Puja" button that leads to the enquiry form is clicked | `cta_destination`, `link_location`, `page_name`, `link_text` |
| `form_start` | The visitor first clicks or types into the enquiry form | `form_name`, `first_field` |
| `form_error` | The form is submitted with missing fields or an invalid phone number | `form_name`, `error_type` (`missing_required` / `invalid_phone`) |
| `copy_contact` | The phone number or email is copied | `contact_type` (`phone` / `email`), `page_name` |

### Engagement

| Event | When it fires | Parameters |
|---|---|---|
| `scroll_depth` | 25%, 50%, 75% and 90% of a page scrolled (once each per page view) | `percent_scrolled`, `page_name` |
| `faq_open` | An FAQ question is opened | `faq_question`, `page_name` |
| `gallery_filter` | A gallery filter button is used | `filter_name` |
| `language_change` | The visitor picks a language (also sets the user property `site_language`) | `language`, `link_location` |
| `menu_open` | The mobile menu is opened | `page_name` |
| `popup_view` | The 20-second "Need help choosing your puja?" popup appears | `popup_name`, `page_name` |
| `popup_close` | The popup is closed | `popup_name`, `close_method` (`close_button` / `backdrop` / `escape_key`) |
| `click_external` | A link to another website is clicked (excluding WhatsApp) | `link_url`, `link_location`, `page_name` |

`link_location` values: `header`, `top_strip`, `mobile_menu`, `mobile_sticky_bar`, `floating_button`, `hero`, `page_hero`, `sidebar`, `cta_section`, `popup`, `footer`, `content`.

`page_name` values: `home`, `about`, `mangal-kaal-sarp-dosh`, `mangal-bhat-puja`, `rudrabhishek-puja`, `vedic-puja-anushthan`, `gallery`, `faq`, `contact`, `privacy-policy`, `refund-policy`, `terms-conditions`, `disclaimer`.

## One-time setup in GA4

1. **Key events** — Admin → Data display → Events (they appear about 24 hours after the first hit). Turn on *Mark as key event* for:
   - `call_click` (done)
   - `whatsapp_click` (done)
   - `generate_lead` (it can only be marked after it has been received once)
2. **Custom dimensions** — Admin → Data display → Custom definitions → *Create custom dimension*. The scope is **Event** for all of these unless noted. Without them, the parameters are collected but can't be used in reports.

   | Dimension name | Event parameter |
   |---|---|
   | Link location | `link_location` |
   | Page name | `page_name` |
   | Puja name | `puja_name` |
   | Puja type (form) | `puja_type` |
   | FAQ question | `faq_question` |
   | Percent scrolled | `percent_scrolled` |
   | Form error type | `error_type` |
   | Gallery filter | `filter_name` |
   | Contact type | `contact_type` |
   | Popup close method | `close_method` |
   | Site language *(scope: User)* | `site_language` |

3. **Enhanced measurement** — Admin → Data streams → web stream → Enhanced measurement (gear icon):
   - Turn **off** *Page changes based on browser history events*. The site sends its own page views, so leaving it on can double-count them.
   - Optional: turn off *Scrolls*, because `scroll_depth` gives more detail (25/50/75/90% per page instead of 90% only).
4. **Google Ads** — done (7 Dec 2026). GA4 is linked to the Ads account *Brajesh vyas* (430-643-4131). `call_click` and `whatsapp_click` are imported from GA4 as **Primary** conversions in the *Contacts* goal (count: One, 90-day click window), so they are used for bidding. When the first real `generate_lead` arrives, mark it as a key event in GA4 and import it into Ads the same way (Goals → Conversions → New conversion → Google Analytics).
   - Don't also add the Ads conversion tag (AW-17888232610) or install the GTM container GTM-WCCXCMDD on the site. That container fires its own call/WhatsApp conversions and would double-count them.
5. **Data retention** — Admin → Data collection and modification → Data retention: set event data to 14 months (the Privacy Policy says 14 months).

## Checking that it works

- Install the *Google Analytics Debugger* Chrome extension and turn it on, then open GA4 → Admin → **DebugView** and click around the live site. Each event appears within a few seconds.
- GA4 → Reports → **Realtime** shows events from the last 30 minutes.

## Adding a new event

Call the helper from anywhere in the main script:

```js
track('event_name', { some_param: 'value' });
```

Use lowercase `snake_case` names of at most 40 characters, and register any new parameter as a custom dimension if you want to report on it.
