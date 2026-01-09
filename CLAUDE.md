# CLAUDE.md - Selva Estates Email Campaign

## Project Overview

This repository contains the **Selva Estates Email Drip Campaign** - a collection of HTML email templates for marketing luxury real estate properties in Tulum, Mexico. The campaign targets high-net-worth individuals interested in Mediterranean-inspired residential estates.

**Brand:** Selva Estates (A Las Piedras Development)
**Sales Partner:** Engel & Völkers Tulum
**Target Market:** North American luxury real estate investors

## Repository Structure

```
email/
├── selva-email-day0.html      # Welcome & Introduction (Day 0)
├── selva-email-day3.html      # Investment Opportunity (Day 3)
├── selva-email-day7.html      # Design & Architecture (Day 7)
├── selva-email-day12.html     # Design & Architecture continued (Day 12)
├── selva-email-day18.html     # Limited Availability/Urgency (Day 18)
├── selva-email-day25.html     # Extended nurture content (Day 25)
├── selva-email-day32.html     # Extended nurture content (Day 32)
├── selva-email-day40.html     # Final nurture email (Day 40)
├── simple_flowchart.html      # Campaign structure documentation
├── index.html                 # Master template (with embedded images)
└── CLAUDE.md                  # This file
```

## Campaign Structure

The email drip campaign follows this sequence for **Campaign 1: Initial Inquiry Nurture**:

| Day | Email | Purpose |
|-----|-------|---------|
| 0 | Welcome & Introduction | Introduce Selva Estates, Mediterranean design |
| 3 | Tulum Destination | Highlight Tulum's growth, new airport access |
| 7 | Investment Opportunity | Present pricing value ($391/sq ft) |
| 12 | Design & Architecture | Showcase luxury finishes and residences |
| 18 | Limited Availability | Create urgency (only 18 estates) |
| 25+ | Extended Nurture | Additional value propositions |

**Lead Routing After Campaign 1:**
- High Engagement → Campaign 3: Hot Lead/Decision Stage
- Medium Engagement → Campaign 2: Qualified Lead Nurture
- Low Engagement → Re-engagement Campaign (after 30 days)

## Technical Standards

### Email HTML Structure

All email templates follow this structure:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <!-- MSO conditional comments for Outlook -->
    <style type="text/css">
        /* Reset styles, mobile responsive styles */
    </style>
</head>
<body>
    <!-- Preheader text (hidden preview) -->
    <!-- Email wrapper table (100% width) -->
        <!-- Email container table (700px max-width) -->
            <!-- Content sections -->
        <!-- End email container -->
    <!-- End email wrapper -->
</body>
</html>
```

### Key Technical Requirements

1. **Table-Based Layout**: Use nested tables for layout (not CSS flexbox/grid)
2. **Inline Styles**: All critical styles must be inline
3. **700px Max Width**: Email container is 700px for desktop, 100% for mobile
4. **Mobile Responsive**: Media query breakpoint at `max-width: 700px`

### Outlook Compatibility

Templates include VML (Vector Markup Language) for background images in Outlook:
```html
<!--[if gte mso 9]>
<v:rect xmlns:v="urn:schemas-microsoft-com:vml" fill="true" stroke="false" style="width:700px;">
<v:fill type="frame" src="[image-url]" color="#2a3a2a" />
<v:textbox inset="0,0,0,0">
<![endif]-->
<!-- Content here -->
<!--[if gte mso 9]>
</v:textbox>
</v:rect>
<![endif]-->
```

### Personalization Variables

Templates use placeholder variables for email platform integration:
- `%recipient.first_name%` - Recipient's first name

## Design System

### Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Dark Forest Green | `#2a3a2a` | Primary background |
| Darker Green | `#1e281e` | Footer background |
| Gold/Bronze | `#b59f78` | Accent color, headings, CTAs |
| Off-White | `#f5f0eb` | Primary text |
| Light Cream | `#e8e4d8` | Secondary text, bullet points |
| White | `#ffffff` | Emphasis text |
| Dark Overlay | `rgba(25, 35, 25, 0.94)` | Background image overlay |

### Typography

- **Headings**: Georgia, serif (28px for h2)
- **Body Text**: Arial, sans-serif (17px body, 16px bullets)
- **Line Height**: 26-28px for body text

### Mobile Adjustments

```css
@media screen and (max-width: 700px) {
    h1 { font-size: 26px !important; }
    h2 { font-size: 22px !important; }
    .mobile-padding { padding: 30px 20px !important; }
    .mobile-button { max-width: 280px !important; }
}
```

## Asset URLs

### Brand Logos
- **Selva Estates Logo**: `https://cdn.spark.re/uploads/material/upload/fddc5f6c775f4213a50d31ed9bf96781/3__1___1_.png`
- **Las Piedras Logo**: `https://cdn.spark.re/uploads/material/upload/1d2baa56c61b1e350d0fd737f81caa87/Asset_44_900x.png`
- **Engel & Völkers Logo**: `https://www.evtulum.com/wp-content/uploads/2024/11/EngelVolkersTulum-logo_colorfin-300x73.png`

### Background Images
- Leaf Accent 1: `https://www.selvaestates.com/wp-content/uploads/2025/03/Selva_Leaf-Accent-Image-1-scaled.jpg`
- Leaf Accent 2: `https://www.selvaestates.com/wp-content/uploads/2025/03/Selva_Leaf-Accent-Image-2-scaled.jpg`

### Property Images
Images are hosted on `https://www.selvaestates.com/wp-content/uploads/2025/`

## Common Components

### CTA Button Pattern
```html
<table border="0" cellpadding="0" cellspacing="0" align="center" class="mobile-button">
    <tr>
        <td align="center" style="background-color: #b59f78;">
            <a href="[URL]"
               style="display: block; padding: 16px 40px; font-size: 15px; color: #ffffff; text-decoration: none; letter-spacing: 0.5px; text-transform: uppercase; font-family: Arial, sans-serif;">
                [Button Text]
            </a>
        </td>
    </tr>
</table>
```

### Footer Pattern
All emails include a standard footer with:
1. Las Piedras logo
2. Partnership credit line
3. Engel & Völkers logo
4. Contact information (phone, email)
5. Instagram social link
6. Legal disclaimer
7. Copyright and unsubscribe links

## Development Workflow

### Creating a New Email

1. Copy an existing template (e.g., `selva-email-day0.html`) as a base
2. Update the `<title>` tag with the email subject
3. Update the preheader text (hidden preview snippet)
4. Modify content sections while maintaining table structure
5. Update CTA links with appropriate UTM parameters
6. Test in email preview tools

### UTM Parameter Convention

CTAs use this UTM structure:
```
?utm_source=email&utm_medium=drip&utm_campaign=[campaign_name]
```

Example campaign names:
- `initial_inquiry`
- `investment_opportunity`
- `mediterranean_escape`

### Testing Checklist

- [ ] Outlook 2016+ rendering (VML backgrounds)
- [ ] Gmail web and mobile
- [ ] Apple Mail
- [ ] Mobile responsive (< 700px viewport)
- [ ] All images have alt text
- [ ] Links work correctly
- [ ] Personalization variables render
- [ ] Preheader displays correctly

## Key Business Information

### Property Details
- **Total Units**: 18 Mediterranean-inspired residences
- **Location**: Losantos, Aldea Zama, Tulum, Mexico
- **Price Point**: $391/sq ft (VIP pricing)
- **Sizes**: 1,108 - 3,400 sq ft
- **Completion**: Fall 2027
- **Price Range**: $400K - $1.2M+ USD

### Residence Types
Named after European destinations:
- Capri
- Amalfi
- Ibiza
- Monaco

### VIP Savings
- 1-bedroom: $15,000 off
- 2-bedroom: $35,000 off
- 3-bedroom: $50,000 off

## Contact Information

- **Website**: https://www.selvaestates.com
- **Email**: info@selvaestates.com
- **Phone**: 604.561.5363
- **Instagram**: @selvaestates

## Notes for AI Assistants

When modifying these email templates:

1. **Preserve Table Structure**: Email clients require table-based layouts
2. **Keep Inline Styles**: External CSS is stripped by most email clients
3. **Maintain VML Comments**: Required for Outlook background images
4. **Test Responsiveness**: Always verify mobile media queries work
5. **Use Existing Colors**: Stay within the established color palette
6. **Match Typography**: Use Georgia for headings, Arial for body
7. **Include Alt Text**: All images must have descriptive alt attributes
8. **Update UTM Params**: When adding new CTAs, use proper tracking
9. **Keep Footer Consistent**: Footer structure should match across all emails
10. **Preserve Personalization**: Keep `%recipient.first_name%` variables intact
