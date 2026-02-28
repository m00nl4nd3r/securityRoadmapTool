# 🛡️ Security Roadmap Tool

A web-based tool for MDR providers to create strategic security roadmaps with customers. Generate professional roadmaps with prioritized short-term and long-term security initiatives.

## Features

- **Intelligent Recommendations** - Automated gap analysis and priority scoring
- **Timeline View** - Visual roadmap with 0-6 month and 6-18 month initiatives  
- **Compliance Mapping** - Support for PCI DSS, HIPAA, GDPR, NIST, ISO 27001, CMMC, SOX, CCPA
- **Export Options** - Print to PDF or export to HTML with customer branding
- **Zero Dependencies** - Single HTML file, no installation required

## Quick Start

```bash
# Clone and run
git clone https://github.com/m00nl4nd3r/securityRoadmapTool.git
cd securityRoadmapTool
open security-roadmap-tool.html
```

Or just download `security-roadmap-tool.html` and open it in your browser.

## Usage

1. Enter company information and select current security controls
2. Choose compliance requirements and security goals
3. Add custom initiatives (optional)
4. Generate roadmap
5. Print to PDF or export to HTML

## Customization

Edit the recommendation logic in `generateShortTermRecommendations()` and `generateLongTermRecommendations()` functions to match your security framework.

## Technical Details

- **Stack**: Pure HTML, CSS, JavaScript
- **Dependencies**: None
- **Browser Support**: Chrome, Firefox, Safari, Edge
- **Print Optimized**: Clean page breaks, customer name in filename

## License

MIT License - see [LICENSE](LICENSE) file

## Contributing

Pull requests welcome. Please maintain the single-file architecture and test across browsers.

---

Made for the cybersecurity community by [@m00nl4nd3r](https://github.com/m00nl4nd3r)
