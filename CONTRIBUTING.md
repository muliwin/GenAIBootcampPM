# Contributing to GenAI Bootcamp

Thank you for participating in the GenAI Product Management Bootcamp! This guide will help you submit your assignments properly.

## 📝 Submission Process

### Step 1: Set Up Your Environment

1. **Clone the repository** (if not already done):
   ```bash
   git clone [repository-url]
   cd AzureBootcampPM
   ```

2. **Create a branch** for your work (recommended):
   ```bash
   git checkout -b submissions/[your-name]
   ```

### Step 2: Complete Your Assignment

1. **Navigate to the appropriate templates folder**:
   ```bash
   cd templates
   ```

2. **Copy the template** to the submissions folder:
   
   For Assignment 1:
   ```bash
   mkdir ../submissions/assignment1/[your-name]
   cp assignment1-submission.md ../submissions/assignment1/[your-name]/submission.md
   ```
   
   For Assignment 2:
   ```bash
   mkdir ../submissions/assignment2/[your-name]
   cp assignment2-submission.md ../submissions/assignment2/[your-name]/submission.md
   ```

3. **Complete the submission**:
   - Edit `submission.md` with your responses
   - Add screenshots, images, or other assets to your folder
   - Ensure all file paths and links are correct

### Step 3: Submit Your Work

1. **Add your files**:
   ```bash
   git add submissions/assignment1/[your-name]/
   # or
   git add submissions/assignment2/[your-name]/
   ```

2. **Commit your changes**:
   ```bash
   git commit -m "Assignment [1/2] submission - [Your Name]"
   ```

3. **Push to the repository**:
   ```bash
   git push origin submissions/[your-name]
   ```

4. **Create a Pull Request** (if required by your facilitator):
   - Go to the repository on GitHub
   - Click "Pull Requests" → "New Pull Request"
   - Select your branch
   - Add a descriptive title: "Assignment [1/2] - [Your Name]"
   - Submit for review

## 📋 Submission Checklist

Before submitting, verify:

- [ ] All required sections are completed
- [ ] All reflection questions have substantive answers (150+ words for main questions)
- [ ] Screenshots/images are included and properly named
- [ ] File paths and links work correctly
- [ ] Markdown formatting is correct (preview your submission)
- [ ] No sensitive information is included
- [ ] Your submission follows the folder structure guidelines

## 📁 Folder Structure

Your submission should follow this structure:

```
submissions/
├── assignment1/
│   └── [your-name]/
│       ├── submission.md
│       ├── dashboard-screenshot-1.png
│       └── dashboard-screenshot-2.png
└── assignment2/
    └── [your-name]/
        ├── submission.md
        ├── wireframe-main.png
        ├── pixel-perfect-desktop.png
        └── pixel-perfect-mobile.png
```

## 🔒 Privacy & Confidentiality

- **Do not include** sensitive data, API keys, passwords, or proprietary information
- **Use public datasets** or anonymized/mock data for demonstrations
- **Redact** any Microsoft internal information if using internal resources
- **Follow** Microsoft's data handling and security policies

## ✅ Quality Guidelines

### Written Content
- Write clearly and concisely
- Use proper grammar and spelling
- Structure your thoughts logically
- Provide specific examples and evidence
- Cite sources when referencing external content

### Visual Content
- Use high-quality screenshots (at least 1920px width for desktop)
- Ensure text is readable in images
- Crop images to show relevant content only
- Use descriptive file names (e.g., `dashboard-kpi-view.png`)
- Export at 2x resolution for retina displays

### Code & Technical Content
- Format code blocks properly in Markdown
- Include comments where helpful
- Test all commands and links before submitting
- Provide context for technical decisions

## 🤝 Collaboration Guidelines

### Encouraged
- Discussing concepts and approaches with peers
- Sharing resources and learning materials
- Asking questions in discussion forums
- Peer review and feedback

### Not Allowed
- Copying another participant's work
- Submitting identical submissions as another person
- Using someone else's screenshots or designs without attribution

## ❓ Getting Help

### Before Asking for Help
1. Review the [ASSIGNMENTS.md](./ASSIGNMENTS.md) carefully
2. Check the [RESOURCES.md](./RESOURCES.md) for troubleshooting
3. Search for similar issues online or in documentation

### Where to Get Help
- **Technical Issues**: Contact your bootcamp facilitator
- **Tool Access Problems**: Reach out to your organization's IT support
- **Assignment Clarifications**: Post in the discussion forum or email facilitator

## 🔄 Resubmissions

If you need to update your submission:

1. Make changes to your files in the submission folder
2. Commit the changes:
   ```bash
   git add submissions/[assignment]/[your-name]/
   git commit -m "Update Assignment [1/2] submission - [Your Name]"
   git push
   ```

3. Notify your facilitator if a resubmission requires re-review

## 🎓 Academic Integrity

By submitting your work, you confirm that:
- This is your original work
- You have properly attributed any external sources
- You followed the collaboration guidelines
- You complied with all bootcamp policies

## 📜 License

By contributing to this repository, you agree that your submissions may be used for educational purposes within the bootcamp context.

---

**Thank you for your participation!** Your submissions help create a valuable learning experience for everyone in the bootcamp. 🚀
