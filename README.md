# Native Ads Expert Skill for Healthcare Insurance Lead Generation

> **Expert-level native advertising strategy and execution for Healthcare.com campaigns across Taboola, Outbrain, Google Discovery, and Newsbreak**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform: Claude Code](https://img.shields.io/badge/Platform-Claude%20Code-blue)](https://claude.ai/code)
[![Compliance: CY2026 Medicare](https://img.shields.io/badge/Compliance-CY2026%20Medicare-green)](#compliance)

## 🎯 What Is This?

This Claude Code skill transforms Claude into a world-class native advertising strategist specializing in healthcare insurance lead generation. It automates the creation of compliant, high-converting native ad funnels for Medicare (65+) and Under-65 (ACA, COBRA) audiences.

**Built for**: Healthcare.com marketing teams generating insurance leads through native advertising platforms

**Automatically generates**:
- ✅ Native ad headlines optimized for each platform
- ✅ Full advertorial copy (600-1200 words) with 70/30 content/sales ratio
- ✅ Conversion-focused landing pages with proper forms and CTAs
- ✅ Complete Medicare CY2026 compliance checking
- ✅ All required disclaimers and consent language

## 🚀 Quick Start

### Installation

1. **Clone this repository**:
```bash
git clone https://github.com/[your-username]/native-ads-skill.git
cd native-ads-skill
```

2. **Link to Claude Code**:
In your Claude Code configuration, add this skill folder:
```bash
claude-code config add-skill ./native-ads-skill
```

3. **Invoke the skill**:
```bash
# In Claude Code chat
/native-ads-skill

# Or reference it in your prompt
"Create a Medicare Advantage native ad campaign using the native ads skill"
```

### First Campaign in 3 Steps

**Step 1**: Define your audience
```
"Create a native ad funnel targeting people turning 65, focusing on dental coverage benefits in Medicare Advantage Plans, for Taboola and Outbrain"
```

**Step 2**: Claude automatically:
- Runs expert review on strategy
- Determines compliance mode (Medicare 65+ = strict)
- Generates complete 3-stage funnel
- Applies all required disclaimers
- Provides A/B testing recommendations

**Step 3**: Review and launch
- All assets delivered organized and ready
- Compliance checklist included
- Platform-specific optimizations noted

## 📁 Repository Structure

```
native-ads-skill/
├── SKILL.md                          # Main skill logic and prompts
├── README.md                         # This file
├── tools/
│   └── compliance-checker.md         # Full CY2026 Medicare compliance guide
├── templates/
│   ├── headline-formulas.md          # 50+ proven headline templates
│   ├── advertorial-templates.md      # Full advertorial frameworks
│   └── landing-page-templates.md     # Landing page structures
├── personas/
│   └── expert-profiles.md            # Expert personas to emulate
├── examples/
│   ├── medicare-advantage-campaign.md
│   ├── medicare-supplement-campaign.md
│   └── aca-u65-campaign.md
└── assets/
    ├── successful-examples/          # Screenshots of winning campaigns
    └── CY2026-Guidance-Document.pdf  # Official compliance document
```

## 💡 Key Features

### 1. Automatic Expert Review Integration
Every campaign automatically runs through the expert-review skill before generation, ensuring strategic quality before execution.

### 2. CY2026 Medicare Compliance
- **Strict compliance mode** for 65+ Medicare audiences
- **Relaxed mode** for Under-65 (ACA/COBRA) campaigns
- Prohibited word detection and replacement
- Required phrase enforcement
- Automatic disclaimer application

### 3. Platform-Specific Optimization
- **Taboola**: Curiosity-driven, sensational angles
- **Outbrain**: Premium, trust-building content
- **Google Discovery**: Direct value propositions
- **Newsbreak**: News-relevant, local angles

### 4. Full Funnel Generation
```
Stage 1: Native Ad → Stage 2: Advertorial → Stage 3: Landing Page → Stage 4: Thank You
```

### 5. Built-In A/B Testing Guidance
- Multiple headline variations per campaign
- Testing recommendations by element
- Success metrics defined

## 🎓 How It Works

### The Native Ad Funnel Architecture

```mermaid
graph LR
    A[Native Ad<br/>Taboola/Outbrain] -->|High CTR| B[Advertorial<br/>600-1200 words]
    B -->|Engaged Reader| C[Landing Page<br/>Lead Capture]
    C -->|Form Submit| D[Thank You<br/>Set Expectations]
```

**Stage 1: Native Ad**
- Purpose: Generate curiosity and initial click
- Format: Image + Headline (50-90 characters)
- Goal: CTR 0.3-1%+

**Stage 2: Advertorial**
- Purpose: Educate, build trust, pre-sell
- Format: 70% valuable content / 30% conversion messaging
- Goal: 2+ min time on page, 70%+ scroll depth

**Stage 3: Landing Page**
- Purpose: Capture lead
- Format: Benefits, form, disclaimers
- Goal: 20-40% form completion rate

### Compliance Decision Tree

```
Target Audience?
├─ 65+ Medicare → STRICT Compliance
│  ├─ Use "Medicare Advantage Plans" (always with "Plans")
│  ├─ Use "may" not "can"
│  ├─ Use "licensed insurance agent"
│  ├─ No "best," "qualify," "senior," "personalized"
│  ├─ ZIP code only required (or full PII with consent)
│  └─ All CY2026 disclaimers required
│
└─ Under 65 (ACA/COBRA) → RELAXED Compliance
   ├─ More language flexibility
   ├─ Can use "best," "personalized," etc.
   └─ Standard TCPA consent required
```

## 📊 Proven Results

This skill is built on research showing:
- **52% higher viewability** than banner ads
- **20X engagement rate** vs. traditional display
- **Industry-leading CPL** for healthcare insurance leads

### Example Success Metrics
- Native Ad CTR: 0.5-1.2%
- Advertorial Engagement: 2:30 avg. time on page
- Landing Page Conversion: 25-35%
- Lead Quality: 60%+ call connect rate

## 🛠️ Advanced Usage

### Custom Campaigns

```
"Create a D-SNP campaign targeting Medicare + Medicaid dual-eligible individuals, emphasizing grocery allowance benefits (with SSBCI disclaimer), for Q1 2026 launch on Outbrain"
```

### Seasonal Optimization

```
"Generate AEP campaign for October 15 launch, urgency-focused, comparing Original Medicare vs Medicare Advantage Plans, testing 3 headline variations"
```

### Multi-Audience

```
"Create parallel campaigns: one for Turning 65 (Medicare) and one for Self-Employed (ACA), same money-saving angle, platform-optimized for Taboola"
```

## ⚖️ Compliance & Legal

### Medicare Marketing Compliance

This skill implements the **CY2026 Medicare Marketing Guidelines** as provided by CMS and enforced by major carriers (Humana, UnitedHealthcare, Aetna, etc.).

**Key compliance features**:
- Prohibited word detection (140+ restricted terms)
- Required phrase enforcement (25+ mandatory terms)
- Automatic disclaimer insertion (15+ disclaimer types)
- Form field validation (Medicare-specific rules)
- Carrier review flagging for MA campaigns

**⚠️ Important**: While this skill automates compliance checking, **all Medicare Advantage campaigns must still be reviewed by insurance carriers** before launch. This is a CMS requirement.

### Under-65 Compliance

For ACA, COBRA, and other under-65 products:
- Standard advertising laws apply
- TCPA consent required for PII collection
- No carrier review necessary
- More creative flexibility

## 📚 Resources & Documentation

### Inside This Repository

- **[SKILL.md](SKILL.md)**: Complete skill documentation with all formulas, strategies, and workflows
- **[Compliance Checker](tools/compliance-checker.md)**: Exhaustive CY2026 Medicare compliance guide with all disclaimers
- **[Headline Formulas](templates/headline-formulas.md)**: 50+ proven headline templates across 15 categories
- **[Successful Examples](examples/)**: Real campaign examples for Medicare and Under-65

### External Resources

**Native Advertising Best Practices**:
- [Native Ads Help Healthcare Brands](https://marketing.sfgate.com/blog/how-native-advertising-and-sponsored-content-can-help-health-companies-attract-new-business)
- [How to Write Native Ad Copy that Drives Clicks](https://www.outbrain.com/blog/native-advertising-copywriting/)

**Copywriting Formulas**:
- [8 Copywriting Formulas That Sell](https://copymaister.com/formulas/eight-proven-copywriting-formulas/)
- [How to Write Powerful Advertorials](https://www.buysellads.com/blog/how-to-write-powerful-advertorials-that-sell)

**Platform Guides**:
- [Taboola Case Studies](https://www.taboola.com/resources/case-studies)
- [Outbrain vs. Taboola Comparison](https://contenthurricane.com/blog/outbrain-vs-taboola-2024/)

## 🤝 Contributing

We welcome contributions! This skill improves as we learn more about what works in native advertising for healthcare insurance.

**Ways to contribute**:
- Share successful campaign examples
- Report compliance edge cases
- Suggest new headline formulas
- Add platform-specific tips
- Improve documentation

**To contribute**:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-headline-formula`)
3. Commit your changes (`git commit -am 'Add 10 new headline variations'`)
4. Push to the branch (`git push origin feature/new-headline-formula`)
5. Create a Pull Request

## 🏥 About Healthcare.com

Healthcare.com is a leading healthcare insurance marketing platform connecting consumers with licensed insurance agents. We specialize in Medicare (65+) and Under-65 (ACA, COBRA, Short-Term) insurance lead generation.

**Our approach**:
- Compliant, consumer-first marketing
- Multi-channel lead generation (Native, SEM, SEO, Social)
- 6+ million users served
- Partnerships with major carriers (Humana, UnitedHealthcare, Aetna, Wellcare, etc.)

## 📝 License

MIT License - see [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

Built on research from:
- Native advertising industry leaders
- Healthcare.com's internal compliance team
- Direct response copywriting experts
- Platform-specific best practices (Taboola, Outbrain, Google)

Special thanks to the CMS for clear Medicare marketing guidelines and to insurance carriers for their partnership in compliant lead generation.

---

## 🚨 Disclaimer

This skill provides guidance and automation for native advertising campaigns but does not replace:
- Legal review by qualified attorneys
- Carrier review of Medicare Advantage campaigns (required by CMS)
- Your organization's internal compliance processes
- Professional judgment on marketing strategy

**Always err on the side of caution with compliance.** When in doubt, consult your compliance team or legal counsel.

---

## 📞 Support & Questions

**For skill-related questions**:
- Open an issue in this repository
- Review the [SKILL.md](SKILL.md) documentation
- Check the [Compliance Checker](tools/compliance-checker.md) for Medicare questions

**For Healthcare.com-specific questions**:
- Contact your compliance team
- Reference the CY2026 Guidance Document (included in repo)

---

**Ready to generate world-class native ad campaigns? Clone this repo and start creating compliant, high-converting funnels today.** 🚀

```bash
git clone https://github.com/[your-username]/native-ads-skill.git
cd native-ads-skill
# Link to your Claude Code and start generating
```
