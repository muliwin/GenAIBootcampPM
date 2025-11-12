# 📋 GenAI Bootcamp Assignments

This document contains detailed instructions for both bootcamp assignments. Read each section carefully and follow the steps to complete your work.

---

## 📊 **Assignment 1: GitHub Spark – Telemetry Dashboard**

### **Motivation**

As a PM, your responsibility is **product success**. In a data-driven organization, success isn't just shipping features—it's proving impact.

Defining **usage metrics** during feature definition enables measurable outcomes and informed decisions.

**GenAI in GitHub Spark** empowers PMs by automating insights, surfacing trends, and predicting adoption.

---

### **Objective**

Use **GitHub Spark + GenAI** to create a telemetry dashboard that tracks usage metrics, highlights anomalies, and provides actionable insights for next steps.

---

### **Steps**

#### **1. Validate Access**

- Confirm you have a **GitHub EMU (Enterprise Managed User) account**
- Ensure your EMU account has access to **GitHub Spark**
- If you don't have access, contact your bootcamp facilitator

#### **2. Choose a Dataset**

Select one of the following data sources:

**Option A: Public Example (No Auth Required)**
- Data.gov: <https://data.gov>
- Example: Digital Analytics Program (DAP)
  - API Endpoint: <https://api.gsa.gov/analytics/dap>
  - Provides web analytics for U.S. government websites

**Option B: Internal Resources**
- Kusto clusters (Azure Data Explorer)
- Application Insights
- Your product's telemetry system

**Option C: Other Public APIs**
- Any REST API providing usage/telemetry data
- Examples: GitHub API, Twitter API, Open Weather API (for demonstration)

#### **3. Understand the Dataset**

Before building your dashboard, analyze your chosen dataset:

- **Identify Key Metrics**: Examples include:
  - Daily Active Users (DAU)
  - Adoption percentage
  - Engagement time
  - Error rate
  - Feature usage frequency
  
- **Note Dimensions**: Consider:
  - Time (hourly, daily, weekly trends)
  - Device type (mobile, desktop, tablet)
  - Region/geography
  - User segments

#### **4. Define Your Spark Prompt**

Create a clear, specific prompt for GitHub Spark. Here's an example:

```
Create a telemetry dashboard using the DAP dataset.

Track the following metrics:
- Daily Active Users (DAU)
- Average session duration
- Bounce rate

Requirements:
- Highlight anomalies in the last 14 days
- Forecast trends for the next week
- Suggest 3 actionable steps to improve adoption

Display:
- Time-series charts for each metric
- Anomaly markers with explanations
- Summary statistics panel
- Forecast visualization with confidence intervals
```

**Tips for Better Prompts**:
- Be specific about metrics and time ranges
- Request both visualizations AND insights
- Ask for actionable recommendations
- Specify the format you want (charts, tables, summaries)

#### **5. Build the Dashboard**

- Use Spark's AI features to generate charts, summaries, and forecasts
- Iterate on your prompts to refine the output
- Add context or constraints if needed
- Ensure KPIs align with product success criteria

**Iteration Examples**:
- "Add a comparison view for this week vs. last week"
- "Highlight the top 3 anomalies with severity scores"
- "Include a drill-down panel for regional breakdown"

#### **6. Deliverables**

Submit the following in the `submissions/assignment1/` folder:

1. **Dashboard Output**:
   - Screenshot(s) of your dashboard
   - OR shareable link to your Spark project (if available)

2. **Reflection Document** (use the template provided):
   - How did AI help define metrics and interpret insights?
   - What next steps would you take based on the data?
   - What challenges did you encounter?
   - How would you improve this dashboard?

---

### **Discussion Questions**

Reflect on these questions in your submission:

1. **Data Integration**:
   - What additional data sources could improve this dashboard?
   - How would you combine multiple data streams for deeper insights?

2. **Predictive Insights**:
   - How can predictive insights influence roadmap decisions?
   - What confidence level would you need to act on a forecast?

3. **PM Workflow**:
   - How would you integrate this dashboard into your PM workflow?
   - Who are the stakeholders who would benefit from this data?
   - What decisions could this dashboard inform?

4. **AI Capabilities**:
   - What did GenAI do well in this exercise?
   - What limitations did you encounter?
   - How did AI change your approach compared to manual analysis?

---

### **Success Criteria**

Your submission should demonstrate:

- ✅ Clear understanding of relevant metrics for your chosen domain
- ✅ Effective use of GenAI to generate visualizations and insights
- ✅ Ability to identify anomalies and trends
- ✅ Actionable recommendations based on data
- ✅ Thoughtful reflection on AI's role in PM workflows

---

## 🎨 **Assignment 2: Figma Make – AI-Enhanced Prototyping**

### **Motivation**

- **Microsoft Rapid Prototyping**: Agile, design-driven ideation for fast concept validation
- **Pixel-Perfect Demos**: Deliver vision clarity and improve research quality at high velocity
- **GenAI Acceleration**: Transform rough ideas into polished prototypes in minutes

---

### **Objective**

Use **GenAI in Figma Make** to create:

1. A **rapid wireframe** for a feature concept
2. A **pixel-perfect demo** for stakeholder validation

---

### **Steps**

#### **1. Validate Access**

- Ensure you have access to **Figma** with a professional or education account
- Verify you can use **Figma Make** and its AI features
- If you don't have access, request it from your bootcamp facilitator

#### **2. Understand Two PM Use Cases**

**Use Case A: Rapid Prototyping**
- **Goal**: Explore ideas quickly for early validation
- **Audience**: Internal teams, brainstorming sessions
- **Fidelity**: Low to medium (wireframes, basic interactions)
- **Speed**: Minutes to hours

**Use Case B: Pixel-Perfect Demo**
- **Goal**: Communicate vision clearly for stakeholders and research
- **Audience**: Executives, customers, user research participants
- **Fidelity**: High (polished design, realistic data)
- **Speed**: Hours to days (but much faster with AI)

#### **3. Choose Your Feature Concept**

Select a feature to prototype. Ideas include:

- **Dashboard**: Telemetry view, analytics panel, admin console
- **User Flow**: Onboarding, checkout, settings configuration
- **Mobile App**: Social feed, task manager, health tracker
- **AI Assistant**: Chat interface, suggestion panel, automation setup

**Recommendation**: Choose something related to Assignment 1 (e.g., a telemetry dashboard) for cohesion.

#### **4. Create Your Prototype**

**Task 1: Rapid Wireframe**

Generate a quick wireframe using AI prompts:

```
Generate a wireframe for a PM telemetry dashboard.

Include:
- Navigation sidebar with main sections
- KPI tiles showing DAU, adoption %, and error rate
- Main chart area for time-series data
- Time-range selector (7d, 14d, 30d, custom)
- Export and filter buttons

Style: Clean, minimalist, low-fidelity grayscale
Layout: Desktop, 1440px width
```

**Task 2: Pixel-Perfect Demo**

Refine your wireframe into a polished demo:

```
Transform this wireframe into a pixel-perfect design.

Requirements:
- Apply Microsoft Fluent Design System
- Use Microsoft brand colors (blues, neutrals)
- Add realistic data to all charts and KPIs
- Include hover states and interactive elements
- Ensure accessibility (WCAG AA contrast ratios)
- Create component variants for reusability

Deliverable: High-fidelity mockup ready for stakeholder presentation
```

#### **5. Apply GenAI Prompts**

Use these advanced techniques:

**Color and Branding**:
```
Suggest a color palette aligned with enterprise design consistency.
Primary: Professional blue
Secondary: Success green, warning amber, error red
Neutrals: Gray scale for text and backgrounds
Ensure WCAG AA compliance for all text combinations.
```

**Responsive Design**:
```
Create a mobile variant (375px width) of the main dashboard screen.
Adapt the layout:
- Stack KPI tiles vertically
- Simplify the chart view
- Use a hamburger menu for navigation
- Ensure touch-friendly tap targets (44px minimum)
```

**Component Reusability**:
```
Extract reusable components:
- KPI Card (with icon, label, value, trend indicator)
- Chart Container (with title, time selector, export button)
- Navigation Item (with icon, label, badge)

Create an auto-layout system for easy modifications.
```

#### **6. Deliverables**

Submit the following in the `submissions/assignment2/` folder:

1. **Prototype Outputs**:
   - Link to your Figma project (with view access)
   - OR screenshots of key screens (wireframe + pixel-perfect)
   - Export at least 3 screens/states

2. **Reflection Document** (use the template provided):
   - How did AI accelerate your design process?
   - Which features were most helpful for PM workflows?
   - Compare time spent vs. manual design approach
   - What would you do differently next time?

---

### **Discussion Questions**

Reflect on these questions in your submission:

1. **Speed & Efficiency**:
   - How can AI-driven prototyping reduce time-to-market?
   - What tasks did AI handle well vs. where you needed manual work?

2. **Integration & Workflow**:
   - What integrations (e.g., telemetry data, spec automation) would make this workflow more powerful?
   - How does this improve collaboration with design teams?
   - Could this replace traditional spec documents?

3. **Quality & Fidelity**:
   - When is a wireframe sufficient vs. needing pixel-perfect?
   - How did AI maintain design consistency?
   - What design principles did you need to enforce manually?

4. **Stakeholder Communication**:
   - How does a visual prototype change stakeholder conversations?
   - What feedback loops become faster with rapid prototyping?
   - How would you use this in customer research?

---

### **Success Criteria**

Your submission should demonstrate:

- ✅ Clear progression from wireframe to high-fidelity design
- ✅ Effective use of GenAI to accelerate design work
- ✅ Alignment with design principles and accessibility standards
- ✅ Thoughtful component architecture for reusability
- ✅ Strong reflection on AI's impact on PM workflows

---

## 📤 **General Submission Guidelines**

### **Format Requirements**

- Use the provided templates in the `templates/` folder
- Include all required sections
- Add screenshots or links as specified
- Write clear, concise reflections (200-500 words per question)

### **File Naming**

```
submissions/
├── assignment1/
│   └── [your-name]/
│       ├── submission.md
│       ├── dashboard-screenshot-1.png
│       ├── dashboard-screenshot-2.png
│       └── data-insights.png
└── assignment2/
    └── [your-name]/
        ├── submission.md
        ├── wireframe.png
        ├── pixel-perfect-desktop.png
        └── pixel-perfect-mobile.png
```

### **Evaluation Criteria**

Each assignment will be evaluated on:

1. **Completeness** (30%): All deliverables submitted
2. **Quality** (30%): Thoughtful execution and attention to detail
3. **AI Usage** (20%): Effective prompts and iteration with AI tools
4. **Insights** (20%): Depth of reflection and discussion responses

---

## 🎯 **Tips for Excellence**

### **For Assignment 1 (Telemetry Dashboard)**:
- Choose metrics that tell a story about user behavior
- Don't just report data—provide interpretation and recommendations
- Think about your audience: what decisions will they make with this data?
- Use AI to explore "what-if" scenarios

### **For Assignment 2 (Figma Prototyping)**:
- Start simple and iterate—don't aim for perfection on the first prompt
- Use real or realistic data—not "lorem ipsum"
- Think about user flows, not just individual screens
- Document your prompt iterations to show your process

### **General Best Practices**:
- **Prompt Engineering**: Be specific, provide context, iterate based on output
- **Critical Thinking**: AI is a tool—apply your PM judgment to validate outputs
- **Documentation**: Capture your process, not just final deliverables
- **Learning**: Focus on what you learned, not just what you produced

---

## ❓ **FAQ**

**Q: Can I use a different tool than specified?**  
A: The assignments are designed for GitHub Spark and Figma Make. If you don't have access, contact your facilitator for alternatives.

**Q: How much time should each assignment take?**  
A: Budget 3-5 hours per assignment, including learning the tools and reflection.

**Q: Can I work with a partner?**  
A: Collaboration is encouraged for learning, but each person must submit their own work and reflections.

**Q: What if I get stuck?**  
A: Review the [RESOURCES.md](./RESOURCES.md) file, ask your facilitator, or discuss with peers. Remember: iteration is part of the process!

**Q: Can I do both assignments on the same feature concept?**  
A: Yes! In fact, this is encouraged. You could build a telemetry dashboard in Assignment 1 and then prototype its UI in Assignment 2.

---

**Ready to start?** Choose your assignment and dive in! Remember: the goal is to learn how GenAI transforms PM workflows. Experiment, iterate, and have fun! 🚀
