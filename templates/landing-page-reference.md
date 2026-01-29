# Landing Page & Thank You Page Reference

This document contains templates and structures for landing pages and thank you pages. These are **optional components** that should only be generated when explicitly requested by the user.

---

## Landing Page Structure: The Conversion Page

### Landing Page Anatomy

```markdown
SECTION 1: ABOVE THE FOLD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[LOGO] Healthcare.com - A non-government website
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

HEADLINE (Primary benefit, 60-90 characters)
Example: "Compare Medicare Advantage Plans in Your Area"

SUBHEADLINE (Secondary benefit/qualifying statement)
Example: "See if you're eligible to enroll in plans with benefits like dental, vision, and hearing coverage"

HERO FORM (3-5 fields maximum on first screen)
- ZIP Code (REQUIRED - only field required for MA)
- [Button: "See Plans"] or [Button: "Get Started"]

TRUST ELEMENTS
- "No cost to compare" + "No obligation to enroll"
- "Speak with a licensed insurance agent"
- "Healthcare.com - Trusted by 6+ million users*"
  (*Internal Healthcare.com data, July 2025)

DISCLAIMER (Above fold, 12pt minimum)
"We can connect you with a licensed insurance agent, or we will provide access to Medicare plans that may be available in your service area."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SECTION 2: BENEFITS / VALUE PROPS
- 3-6 benefit callouts with icons
- Specific to audience (Medicare vs U65)
- Compliance-approved language

Medicare Example Benefits:
✓ Medicare Advantage Plans may include dental coverage
✓ Medicare Advantage Plans may include vision coverage
✓ Medicare Advantage Plans may include hearing coverage
✓ Some plans offer $0 monthly premiums
✓ Prescription drug coverage (MAPD Plans)
✓ Free help from licensed insurance agents

SECTION 3: HOW IT WORKS (Optional but recommended)
Step 1: Enter your ZIP code
Step 2: Compare plans in your area
Step 3: Speak with a licensed insurance agent
Step 4: Enroll in your chosen plan

SECTION 4: SOCIAL PROOF / TRUST
- Carrier logos (if listing benefits/premiums, MUST include carrier disclaimer)
- Testimonials (if available and approved)
- Trust badges
- "We represent carriers such as [Aetna], [Humana], [UnitedHealthcare], [Wellcare], [Anthem Blue Cross and Blue Shield], [HealthSpring℠], and [Zing]."

SECTION 5: FINAL CTA
- Repeat form OR
- Phone number with "Call a licensed insurance agent"
- TTY number for accessibility

SECTION 6: DISCLAIMERS (Full compliance section)
- Medicare Advantage disclaimer
- TPMO disclaimer
- Enrollment period language
- Legal entity disclaimers
- Privacy / CCPA language with links
- See `/tools/compliance-checker.md` for exact required text
```

### Landing Page Form Strategy

**For Medicare Advantage:**
- ONLY require ZIP code initially
- Additional fields (name, phone, email) can be required ONLY if you include "Consent to Contact" language
- Birthdate, gender = optional (must label as optional)

**TCPA Consent Language** (Required when collecting PII):
```
Consent to be contacted. This is a solicitation for insurance. By submitting my information and clicking above, I represent that I am at least 18 years old and provide my express written consent to be contacted by a licensed insurance agent from Healthcare, Inc. at the telephone number, email or physical address I have provided regarding various Medicare plan options, such as Medicare Advantage, Medicare Supplement Insurance and Prescription Drug Plans, through the use of automated telephone dialing systems, pre-recorded messages, email and/or text messages. Opt out at any time by emailing privacy@healthcare.com. I understand that my telephone company may impose charges for these contacts and that an autodialer may be used for calls or texts. I understand this request has been initiated by me and that this is an unscheduled contact request where I am requesting information immediately. I may be contacted even if I am on a government do-not-call list. My consent is not a condition of purchase. I agree to receive emails from Healthcare, Inc. and understand that my consent is subject to Healthcare, Inc.'s Privacy Policy and Terms of Use.
```

---

## Thank You Page Structure

### Thank You Page Anatomy

```markdown
SECTION 1: CONFIRMATION HEADER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[LOGO] Healthcare.com
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

HEADLINE
"Thank You! Your Information Has Been Received"
or
"We're Finding Plans in Your Area"

SUBHEADLINE
Set immediate expectations for next steps

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SECTION 2: WHAT HAPPENS NEXT

Clear timeline and expectations:

✓ Step 1: A licensed insurance agent will review your information
✓ Step 2: You'll receive a call within [timeframe] to discuss your options
✓ Step 3: Compare plans with no cost and no obligation to enroll

SECTION 3: IMPORTANT INFORMATION

Contact Details:
- "Your request has been submitted"
- "A licensed insurance agent will contact you at [phone] or [email]"
- "Call us anytime: [phone number]"
- "TTY users: [TTY number]"

SECTION 4: PREP FOR THE CALL (Optional but recommended)

Help them prepare:
"Before your call, you may want to have ready:"
- Your Medicare number (if applicable)
- Current prescription medications list
- Preferred doctors and hospitals
- Questions about coverage

SECTION 5: ADDITIONAL RESOURCES (Optional)

Link to:
- FAQs
- Plan comparison tools
- Educational articles
- Medicare.gov resources

SECTION 6: DISCLAIMERS

- Privacy policy link
- Terms of use link
- Unsubscribe/opt-out instructions
- Legal entity disclaimer
```

### Thank You Page Best Practices

**DO:**
- Set clear expectations for when they'll be contacted
- Reduce anxiety about the next step
- Provide contact info if they have questions
- Reinforce the value of the call
- Make it easy to prepare for the conversation
- Include opt-out instructions for transparency

**DON'T:**
- Make promises about specific plans or savings
- Create uncertainty about next steps
- Overload with too much information
- Forget accessibility (TTY numbers)
- Skip compliance disclaimers

### Thank You Page Copy Examples

**Medicare Example:**
```
Thank You! We're Here to Help

Your request for Medicare plan information has been received.

What Happens Next:
1. A licensed insurance agent will review your information
2. You'll receive a call within the next business day
3. During the call, you'll be able to:
   - Compare Medicare Advantage Plans in your area
   - Ask questions about coverage, costs, and benefits
   - Get help enrolling in a plan that fits your needs

There's no cost for this service and no obligation to enroll.

Questions before your call?
Call us: 1-800-XXX-XXXX (TTY: 711)
Monday-Friday, 8am-8pm ET

Healthcare.com is a licensed insurance agency representing Medicare plans from top carriers.
```

**ACA Example:**
```
Request Submitted Successfully

Thank you for requesting health insurance information.

Next Steps:
• A licensed insurance agent will contact you within 24 hours
• They'll help you compare Affordable Care Act (ACA) plans
• You'll learn about subsidies you may qualify for
• No cost to compare, no obligation to enroll

Be ready to discuss:
✓ Your household income (for subsidy eligibility)
✓ Any doctors or medications you want covered
✓ Your budget and coverage needs

Need immediate assistance?
Call: 1-800-XXX-XXXX
Monday-Friday, 9am-7pm ET

[Privacy Policy] [Terms of Use] [Unsubscribe]
```

---

## When to Use Landing Pages vs Direct Forms

### Use a Full Landing Page When:
- Cold traffic from native ads (need trust-building)
- Complex offers (Medicare with multiple plan types)
- Need compliance disclaimers prominently displayed
- Testing different value propositions
- Higher-ticket conversions requiring more persuasion

### Use a Simpler Form/Quiz When:
- Warm traffic (retargeting, email)
- Straightforward offers (ACA quote)
- Mobile-first campaigns (reduce friction)
- Testing lead quality vs quantity

---

## Mobile Optimization Notes

**Critical for Native Ads (80% mobile traffic):**
- Single column layout
- Large, thumb-friendly buttons (minimum 48px height)
- Form fields stack vertically
- Minimize typing (use dropdowns where possible)
- Auto-zoom prevention (font-size: 16px minimum)
- Fast loading (under 3 seconds)
- Sticky CTA buttons on scroll

---

## Compliance Checklist for Landing Pages

Before launching any landing page:

**Medicare Advantage/Supplement:**
- [ ] "A non-government website" disclosure present
- [ ] "Licensed insurance agent" language (not just "agent")
- [ ] Medicare Advantage includes "Plans"
- [ ] TPMO disclaimer present
- [ ] Legal entity disclaimer present
- [ ] SEP disclaimer if outside AEP
- [ ] TCPA consent if collecting PII beyond ZIP
- [ ] 12pt minimum font size
- [ ] No prohibited words (see main skill)
- [ ] Privacy policy link
- [ ] TTY number for accessibility

**ACA/Under-65:**
- [ ] TCPA consent language on form
- [ ] Privacy policy link
- [ ] Legal entity disclaimer
- [ ] Clear value proposition
- [ ] No misleading claims
- [ ] Opt-out instructions

---

## Testing Recommendations

**A/B Test Elements:**
1. Headline variations (benefit-focused vs question-based)
2. Form placement (above fold vs below benefits)
3. Number of form fields (ZIP only vs multi-field)
4. CTA button text ("See Plans" vs "Get Started" vs "Compare Now")
5. Benefits section order
6. Trust elements (testimonials vs carrier logos vs badges)
7. Page length (short vs long-form)

**Key Metrics:**
- Form start rate (% who click into first field)
- Form completion rate (% who submit)
- Time to complete
- Drop-off point in multi-step forms
- Mobile vs desktop performance
- Lead quality (call connect rate, enrollment rate)

---

## Reference Templates by Audience

### Medicare Advantage (Turning 65)
**Headline:** "Compare Medicare Advantage Plans for 2026"
**Subheadline:** "Turning 65? Explore plans with dental, vision, hearing coverage, and $0 premiums"
**Primary CTA:** "See Plans in My Area"
**Trust Element:** "Trusted by 6+ million users. Speak with a licensed insurance agent at no cost."

### Medicare Supplement (Current Beneficiaries)
**Headline:** "Find Medicare Supplement Insurance That Fits Your Budget"
**Subheadline:** "Compare Medigap plans from top-rated carriers and reduce your out-of-pocket costs"
**Primary CTA:** "Compare Plans Now"
**Trust Element:** "No cost to compare. No obligation to enroll. Licensed agents available 7 days a week."

### ACA (Under 65, Open Enrollment)
**Headline:** "Find Health Insurance Plans with Tax Credits"
**Subheadline:** "See if you qualify for subsidies that could lower your monthly premium to $0"
**Primary CTA:** "Check My Eligibility"
**Trust Element:** "Free service. Licensed agents. Compare all available plans in your area."

### Short-Term Medical (COBRA Alternative)
**Headline:** "Flexible Health Coverage Starting Today"
**Subheadline:** "Get short-term medical insurance while you're between jobs or waiting for coverage"
**Primary CTA:** "Get a Quote"
**Trust Element:** "Fast approval. Coverage can start as soon as tomorrow. No commitment required."

---

## When User Requests Landing Page/Thank You Page

When a user specifically asks for these components:

1. **Clarify the context:**
   - Which advertorial is this for?
   - Medicare or Under-65 audience?
   - Any specific requirements or constraints?

2. **Use the appropriate template** from this document

3. **Apply compliance checks** using `/tools/compliance-checker.md`

4. **Deliver complete copy** with all required sections and disclaimers

5. **Include testing recommendations** specific to the audience and offer
