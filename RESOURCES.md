# 📚 Resources & Setup Guide

This document provides all the resources, tools, and troubleshooting help you need to complete the GenAI PM Bootcamp assignments.

---

## 🔑 **Prerequisites & Access**

### **Assignment 1: GitHub Spark**

#### **Required Access**
- ✅ **GitHub EMU (Enterprise Managed User) Account**
  - Your Microsoft email-based GitHub account
  - Format: `username_microsoft@github.com`
  
- ✅ **GitHub Spark Access**
  - Available to GitHub Enterprise Cloud customers
  - Check access: Visit [github.com/spark](https://github.com/spark)
  - If you don't have access, contact your bootcamp facilitator

#### **How to Validate Access**

1. Navigate to [github.com/spark](https://github.com/spark)
2. Sign in with your EMU account
3. You should see the GitHub Spark interface
4. Try creating a new Spark project to confirm functionality

**Troubleshooting:**
- **Error: "Spark not available"** → Contact your GitHub admin to enable Spark for your organization
- **Can't sign in** → Verify you're using your EMU account, not a personal GitHub account
- **Limited features** → Check your organization's Spark licensing tier

---

### **Assignment 2: Figma Make**

#### **Required Access**
- ✅ **Figma Account** (Professional, Education, or Enterprise tier)
  - Free tier may have limited AI features
  - Check your tier: Settings → Account → Plan

- ✅ **Figma Make AI Features**
  - Available in Figma Professional and above
  - Includes AI-powered design generation and suggestions

#### **How to Validate Access**

1. Sign in to [figma.com](https://www.figma.com)
2. Create a new design file
3. Look for AI features in the toolbar or command palette (Cmd/Ctrl + /)
4. Try typing "Generate..." to see AI options

**Troubleshooting:**
- **No AI features visible** → Upgrade to Professional tier or request access from your organization
- **Limited AI credits** → Check your usage quota in Account Settings
- **Feature not working** → Ensure you're using the latest Figma version (Help → Check for Updates)

---

## 📊 **Data Sources for Assignment 1**

### **Option 1: Digital Analytics Program (DAP) - Recommended**

**API Endpoint:** <https://api.gsa.gov/analytics/dap>

**What it provides:**
- Real-time web analytics for U.S. government websites
- Metrics: Page views, visits, devices, browsers, operating systems
- Time ranges: Real-time, 7 days, 30 days, 90 days

**No authentication required** ✅

**Example API Calls:**
```bash
# Get current visitors
https://api.gsa.gov/analytics/dap/v1.1/reports/now/data

# Get top 20 domains over last 7 days
https://api.gsa.gov/analytics/dap/v1.1/reports/domain/data

# Get device types
https://api.gsa.gov/analytics/dap/v1.1/reports/devices/data
```

**Documentation:** <https://open.gsa.gov/api/dap/>

---

### **Option 2: Data.gov Datasets**

**Website:** <https://data.gov>

**Popular Datasets for Telemetry:**
- [Federal IT Dashboard](https://www.data.gov/federalit/) - Technology spending and performance
- [USA.gov Analytics](https://www.data.gov/usa-gov/) - Government website usage
- [College Scorecard](https://collegescorecard.ed.gov/data/) - Education metrics

**Format:** CSV, JSON, XML  
**Authentication:** Most datasets are public and require no auth

---

### **Option 3: Public APIs**

**GitHub API** - Track repository activity
- Endpoint: <https://api.github.com>
- Metrics: Stars, forks, commits, issues, pull requests
- [Documentation](https://docs.github.com/en/rest)
- Requires: Personal Access Token (free)

**OpenWeather API** - Weather telemetry
- Endpoint: <https://api.openweathermap.org>
- Metrics: Temperature, precipitation, forecasts
- [Documentation](https://openweathermap.org/api)
- Requires: Free API key

**JSON Placeholder** - Mock data for testing
- Endpoint: <https://jsonplaceholder.typicode.com>
- Provides: Posts, comments, users, todos
- No authentication required

---

### **Option 4: Microsoft Internal Resources**

**Kusto (Azure Data Explorer)**
- Query your product's telemetry directly
- Access via Azure portal or Kusto Explorer
- Requires: Azure subscription and data access permissions

**Application Insights**
- Application performance and usage telemetry
- Access via Azure portal
- Requires: Azure subscription and resource permissions

**Power BI Datasets**
- If your team has existing dashboards, export data
- Access via Power BI Service

---

## 🛠️ **Tools & Documentation**

### **GitHub Spark**

**Official Resources:**
- [GitHub Spark Documentation](https://docs.github.com/en/spark)
- [GitHub Spark Best Practices](https://github.blog/spark)
- [Video Tutorial](https://www.youtube.com/github) - Search "GitHub Spark"

**Key Features for PMs:**
- Natural language to dashboard generation
- Automated data visualization
- Anomaly detection
- Trend forecasting
- Export and sharing capabilities

**Tips:**
- Start with simple prompts and iterate
- Be specific about time ranges and metrics
- Ask for explanations of insights, not just charts
- Request multiple visualization types to find the best fit

---

### **Figma & Figma Make**

**Official Resources:**
- [Figma Help Center](https://help.figma.com)
- [Figma AI Features](https://help.figma.com/hc/en-us/articles/figma-ai)
- [Figma YouTube Channel](https://www.youtube.com/figma)
- [Figma Community](https://www.figma.com/community) - Explore templates and examples

**Key Features for PMs:**
- AI-powered design generation
- Component creation and variants
- Auto-layout for responsive design
- Design system integration
- Prototyping and interactive states
- Developer handoff

**Tips:**
- Use detailed prompts for better initial results
- Leverage components for consistency
- Test your prototype on multiple screen sizes
- Use real data instead of placeholders
- Export assets for your submission

**Keyboard Shortcuts:**
- `Cmd/Ctrl + /` - Command palette (access AI features)
- `Cmd/Ctrl + G` - Group selection
- `Cmd/Ctrl + D` - Duplicate
- `Shift + A` - Auto-layout
- `K` - Scale tool

---

## 📖 **Learning Resources**

### **PM & Data Analytics**

**Books:**
- *Lean Analytics* by Alistair Croll & Benjamin Yoskovitz
- *Measure What Matters* by John Doerr
- *The Lean Product Playbook* by Dan Olsen

**Articles:**
- [Defining North Star Metrics](https://amplitude.com/north-star)
- [Product Metrics Guide](https://www.productplan.com/learn/product-metrics/)
- [A/B Testing Best Practices](https://www.optimizely.com/optimization-glossary/ab-testing/)

**Courses:**
- [Google Data Analytics Certificate](https://www.coursera.org/google-certificates/data-analytics-certificate)
- [Product Analytics Micro-Certification](https://learn.reforge.com/programs/product-analytics)

---

### **Design & Prototyping**

**Resources:**
- [Microsoft Fluent Design System](https://fluent2.microsoft.design/)
- [Material Design Guidelines](https://material.io/design)
- [Nielsen Norman Group - Prototyping](https://www.nngroup.com/articles/prototyping-tools/)

**Accessibility:**
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- [Inclusive Design Principles](https://inclusivedesignprinciples.org/)

---

### **GenAI for Product Management**

**Articles:**
- [AI for Product Managers](https://www.lennysnewsletter.com/p/ai-for-product-managers)
- [Prompt Engineering Guide](https://www.promptingguide.ai/)
- [GitHub Copilot for PMs](https://github.blog/ai-and-ml/)

**Communities:**
- [Product Coalition](https://productcoalition.com/)
- [Mind the Product](https://www.mindtheproduct.com/)
- [ProductTank Meetups](https://www.mindtheproduct.com/producttank/)

---

## 🔧 **Technical Setup**

### **For Assignment 1: API Testing**

**Tools for API Exploration:**

**Option 1: Browser** (Simplest)
- Just paste API URL in browser address bar
- Works for GET requests with no authentication

**Option 2: curl** (Command line)
```bash
# Example: Get DAP current visitors
curl https://api.gsa.gov/analytics/dap/v1.1/reports/now/data
```

**Option 3: Postman** (Visual API client)
- Download: <https://www.postman.com/downloads/>
- Import API collections
- Save and organize requests

**Option 4: VS Code Extensions**
- REST Client extension
- Thunder Client extension

---

### **For Assignment 2: Figma Plugins**

**Recommended Plugins:**

**Content & Data:**
- **Content Reel** - Real content and images
- **Unsplash** - Free stock photos
- **Iconify** - Icon library

**Design Systems:**
- **Fluent UI** - Microsoft design components
- **Material Design** - Google design components

**Utilities:**
- **Stark** - Accessibility checker
- **A11y - Color Contrast Checker**
- **Remove BG** - Background removal

**To Install Plugins:**
1. Open Figma file
2. Right-click → Plugins → Manage Plugins
3. Search and install

---

## ❓ **Troubleshooting & FAQs**

### **Assignment 1: Common Issues**

**Issue: GitHub Spark isn't generating useful dashboards**
- ✅ Make your prompt more specific (include metrics, time ranges, chart types)
- ✅ Provide context about what you're measuring
- ✅ Ask for explanations along with visualizations
- ✅ Iterate - refine based on initial output

**Issue: API returns errors or no data**
- ✅ Check API endpoint URL for typos
- ✅ Verify you're using the correct HTTP method (GET vs POST)
- ✅ Some APIs require authentication - check documentation
- ✅ Check rate limits - you may need to wait before retrying

**Issue: Data is hard to interpret**
- ✅ Start with simpler metrics before complex analysis
- ✅ Ask Spark to explain anomalies and trends
- ✅ Request summary statistics before detailed breakdowns
- ✅ Compare time periods (week over week, month over month)

---

### **Assignment 2: Common Issues**

**Issue: Figma AI not generating designs as expected**
- ✅ Be more specific in your prompt (include layout, style, components)
- ✅ Reference design systems (e.g., "using Fluent Design")
- ✅ Break complex designs into smaller prompts
- ✅ Provide examples or inspirations

**Issue: Design looks inconsistent**
- ✅ Create a component library first
- ✅ Define your color palette and typography up front
- ✅ Use Auto-layout for spacing consistency
- ✅ Apply design tokens or styles

**Issue: Prototype doesn't work on mobile**
- ✅ Use constraints and auto-layout properly
- ✅ Test different frame sizes as you design
- ✅ Ensure touch targets are at least 44x44px
- ✅ Simplify navigation for smaller screens

---

### **General Issues**

**Issue: I don't have access to the required tools**
- ✅ Contact your bootcamp facilitator immediately
- ✅ Check with your organization's IT or admin team
- ✅ Alternative tools may be available with approval

**Issue: I'm stuck and don't know what to do next**
- ✅ Review the assignment instructions step-by-step
- ✅ Look at the submission template to see what's expected
- ✅ Check the examples and sample prompts in this guide
- ✅ Reach out to facilitators or fellow participants

**Issue: The assignment is taking too long**
- ✅ Focus on completing the core requirements first
- ✅ Use templates and examples as starting points
- ✅ Let AI do the heavy lifting - don't over-customize
- ✅ Set a time box (e.g., 3-4 hours) and work within it

---

## 📝 **Sample Prompts**

### **GitHub Spark Examples**

**Basic Dashboard:**
```
Create a dashboard showing daily active users, session duration, 
and error rate over the last 30 days using the DAP API data.
```

**With Anomaly Detection:**
```
Analyze the DAP dataset for the last 90 days. Create visualizations 
for page views and device types. Highlight any unusual spikes or 
drops with annotations explaining possible causes.
```

**With Forecasting:**
```
Build a telemetry dashboard tracking website visits over the past 
6 months. Include a 30-day forecast with confidence intervals. 
Suggest 3 data-driven actions to increase adoption.
```

---

### **Figma Make Examples**

**Wireframe:**
```
Create a low-fidelity wireframe for a PM dashboard featuring:
- Top navigation bar with profile and settings
- Sidebar with: Overview, Metrics, Reports, Settings
- Main content area with 4 KPI cards (DAU, Adoption, Errors, NPS)
- Large chart area for time-series data
- Footer with export and share buttons

Style: Grayscale, minimal, clean lines
Size: Desktop 1440x900px
```

**Pixel-Perfect:**
```
Transform this wireframe into a high-fidelity design using 
Microsoft Fluent Design System.

Requirements:
- Use Fluent color palette (primary: #0078D4)
- Typography: Segoe UI
- Add subtle shadows and depth
- Include hover states for interactive elements
- Ensure WCAG AA contrast compliance
- Add realistic data to charts and metrics
- Create component variants for different states
```

**Responsive Design:**
```
Create a mobile-responsive version (375px width) of this dashboard.

Adaptations:
- Collapse sidebar into hamburger menu
- Stack KPI cards vertically (2 columns on mobile)
- Simplify chart to show only key trend
- Make all touch targets minimum 44x44px
- Use progressive disclosure for detailed data
```

---

## 💼 **Microsoft-Specific Resources**

### **Internal Tools**

**For Microsoft Employees:**
- **Kusto.explorer** - Download from Microsoft Store (internal)
- **Azure Data Studio** - [Download](https://docs.microsoft.com/sql/azure-data-studio/download)
- **Power BI Desktop** - [Download](https://powerbi.microsoft.com/desktop/)

**Design Resources:**
- [Microsoft Fluent 2 Design System](https://fluent2.microsoft.design/)
- [Microsoft Brand Guidelines](https://microsoft.sharepoint.com/sites/brand) (internal)
- [Figma Microsoft UI Kit](https://www.figma.com/@microsoft)

---

## 🎓 **Additional Tips for Success**

### **Prompt Engineering Best Practices**

1. **Be Specific**: Include exact metrics, formats, and requirements
2. **Provide Context**: Explain the use case and audience
3. **Iterate**: Start simple, then refine based on output
4. **Use Examples**: Reference existing designs or visualizations
5. **Request Explanations**: Ask AI to justify its choices

### **PM Mindset**

1. **Start with Outcomes**: What decision will this inform?
2. **Think in Metrics**: Define success before building
3. **Iterate Fast**: Perfect is the enemy of done
4. **Validate Assumptions**: Does the data support your hypothesis?
5. **Communicate Clearly**: Stakeholders need insights, not just data

---

## 📧 **Getting Help**

**Bootcamp Facilitator:**
- [Facilitator Name]
- [Facilitator Email]
- Office Hours: [Schedule]

**Technical Support:**
- GitHub Issues: [Link to repo issues page]
- Discussion Forum: [Link if available]

**Tool-Specific Help:**
- GitHub Support: <https://support.github.com>
- Figma Support: <https://help.figma.com>

---

## 🔄 **Version History**

- **v1.0** - Initial release (November 2025)

---

**Ready to get started?** Head back to [ASSIGNMENTS.md](./ASSIGNMENTS.md) and begin your first assignment! 🚀
