# Shikho × RYZE — Course Flow Prototype

An interactive, self-contained prototype showing **Shikho courses living inside the
RYZE (Banglalink) app** — the same mini-program journey Shikho already ships for
bKash, re-skinned in RYZE branding, with a live **API / integration panel** beside
each screen.

🔗 **Open `index.html`** in any browser (no build, no backend). Mobile-friendly;
on a laptop the integration spec panel sits to the right of the device.

## The journey

1. **RYZE app home** (landing) → tap the **shikho** card ("পড়াশোনা এখন RYZE-তেই")
2. **RYZE × Shikho handoff** — SSO via the RYZE identity (no password/OTP)
3. **Profile setup** — name + class (first time only)
4. **Shikho home** — continue learning, subjects, live classes, Shikho AI
5. **Course list → detail** — syllabus, pricing, enroll
6. **RYZE Pay checkout** — charged inside the RYZE gateway
7. **Success** — enrolment active, SMS, handback to Shikho (SSO persists)

Bottom navs: RYZE app (Home / Offers / Explore / Profile) and Shikho
(হোম / কোর্স / শিখো AI / প্রোফাইল).

## Integration panel (what the client sees)

For every screen the right panel shows **Trigger → What happens → API/endpoint →
≙ bKash equivalent**, mapping each step to the existing, proven bKash integration:

| Step | RYZE call | ≙ bKash |
|------|-----------|---------|
| Launch | `ryze.miniapp.open('shikho')` + `/partner/ryze/launch?token=<jwt>` | `bkmp.js` mini-program launch |
| SSO handoff | `POST /api/ryze/exchange` → session + `partner=ryze` cookie | `/api/bkash/exchange`, `resolveBkashEntry` |
| Profile | `saveStudentProfile` | `BkashRegistrationForm` |
| Pricing/order | `getPricing`, `createOrder` | same |
| **Pay** | `initiateRyzePayment` + status poll | `INITIATE_BKASH_PAYMENT_PUBLIC` + pay-by-link |
| Enroll | `confirmEnrollment` + `/notify/sms` | same post-payment webhook |

> **Note:** the `/api/ryze/*` endpoint names are the **proposed RYZE equivalents**
> derived from Shikho's real bKash integration. Swap in RYZE's actual gateway/SDK
> names when available.

## Deploy

Static site — deploy by pointing Vercel / GitHub Pages / Netlify at the repo root
(`index.html`).

---
*Prototype for the Banglalink RYZE × Shikho partnership. Not a production build.*
