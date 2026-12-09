Foodpanda AI Social Media Agent
An educational n8n automation project that turns a content idea into platform-specific social media drafts, generates a matching food image, collects human approval, and records approved posts in Google Sheets.
Disclaimer: This is an educational demonstration using Foodpanda Pakistan as a sample brand. It is not an official Foodpanda campaign or affiliation.

Features
- Accepts a content idea and tone.
- Generates separate LinkedIn, X, and Instagram post drafts.
- Uses structured output parsing for consistent post fields.
- Checks the X post character limit (280 characters).
- Rewrites the X post when it exceeds the character limit.
- Creates an image prompt based on the content idea.
- Generates a food image using Cloudflare Workers AI with FLUX.1 Schnell.
- Converts the returned Base64 image into a file.
- Uploads the image to Cloudinary and retrieves its URL.
- Presents the generated posts and image for human approval.
- Supports approval and rejection.
- Saves approved posts to Google Sheets, one row per platform.
- Records the planned date/time and approval status.
Workflow Overview
1. Manual Trigger starts a workflow run.
2. Set Input Topic & Tone provides the content idea, tone, and planned schedule date/time.
3. Generate Social Media Posts creates LinkedIn, X, and Instagram drafts.
4. Structured Output Parser extracts the platform-specific post fields.
5. Check X Character Limit checks whether the X post is within 280 characters.
6. Rewrite X Post generates a shorter version if the original exceeds the limit.
7. Generate Image Prompt creates a detailed prompt based on the content idea.
8. Generate Food Image sends the prompt to Cloudflare Workers AI (FLUX.1 Schnell).
9. Convert to File converts the Base64 image response into a binary file.
10. Cloudinary Upload stores the image and returns a secure image URL.
11. Human Approval displays the drafts and image for approval or rejection.
12. Approval Check routes the workflow based on the human decision.
13. Prepare Posts for Google Sheets creates one record for each platform.
14. Google Sheets appends the approved LinkedIn, X, and Instagram records.
Technology Stack
- n8n for workflow automation
- Google Gemini for text generation
- Cloudflare Workers AI — FLUX.1 Schnell for image generation
- Cloudinary for image hosting
- Google Sheets for approved-post scheduling records
- Docker for running n8n locally
Brand Voice
The sample brand voice is based on the educational Foodpanda Pakistan scenario:
- Friendly, energetic, fun, relatable, and customer-focused.
- Simple conversational English and short engaging sentences.
- Content relevant to everyday food moments and Pakistani audiences.
- Clear call to action; posts end with a question.
- No invented discounts, prices, offers, or delivery guarantees.
- No misleading claims and no more than two emojis.
See prompts/voice.md for the detailed brand voice guide.
Google Sheets Structure
The workflow appends one row for each approved platform post. The sheet uses these columns:
Column	Description
platform	LinkedIn, X, or Instagram
post_text	Generated post text for that platform
image_url	Cloudinary URL of the generated image
scheduled_at	Planned date and time, including timezone
status	Approval status (for example, Approved)


The workflow records approved posts and their planned schedule in Google Sheets. It does not automatically publish posts to LinkedIn, X, or Instagram.
Setup
Prerequisites
- Docker Desktop
- A running local n8n instance
- Google Gemini API credentials
- Cloudflare account, account ID, and Workers AI API token
- Cloudinary account and upload preset
- Google Sheets OAuth credentials
Import and configure
1. Start your local n8n instance.
2. Import the exported workflow JSON into n8n.
3. Configure the required credentials in n8n.
4. Configure the Cloudflare Workers AI endpoint and account ID.
5. Configure the Cloudinary upload endpoint, cloud name, and unsigned upload preset.
6. Connect the target Google spreadsheet and select the correct worksheet tab.
7. Confirm that the Google Sheet headers match the names listed above.
8. Run the workflow with a sample idea.
9. Review the generated posts and image, then approve or reject the result.
Do not put API tokens, passwords, OAuth client secrets, or other credentials directly in this README or in the exported workflow. Store credentials in n8n's credential manager.

Project Structure
A suggested repository structure:
project-1-foodpanda/
├── README.md
├── prompts/
│   └── voice.md
├── workflow/
│   └── foodpanda-workflow.json
└── screenshots/
Add the workflow export and screenshots after checking them for secrets and private information.
Demo
Add the 2-minute Loom demo URL here:

[YOUR_LOOM_DEMO_LINK](https://www.loom.com/share/1dd7e0fdd16f4706ae5396768e327ed9)


