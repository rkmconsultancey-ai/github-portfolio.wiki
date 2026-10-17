🌐 Deployment and Hosting Guide

This page outlines the step-by-step process for deploying your developer portfolio to the web for free using GitHub Pages. By following these instructions, your live website will be accessible globally via your unique GitHub subdomain (username.github.io).

🛠️ Step 1: Create Your Repository

GitHub Pages relies on a specific naming convention to serve a site from your primary user account.
1. Navigate to [GitHub](https://github.com/) and click the New repository button.
2. Under Repository name, enter exactly:
yourusername.github.io
(Replace yourusername with your actual GitHub username in lowercase letters).
3. Set the repository visibility to Public.
4. Check the box to Add a README file.
5. Click Create repository.

💻 Step 2: Choose Your Tech Stack Approach

Depending on how you are building your website, select the appropriate setup method below:

Option A: Static HTML / CSS / Vanilla JavaScript

If your site consists of simple static files, your deployment is almost instant.
• Ensure your primary file is named exactly index.html and sits in the root directory of your repository.
• GitHub Pages will automatically find this file to serve as the homepage.

Option B: Modern Frameworks (React, Next.js, Vue, Astro)

If you are using a frontend framework, you must build the site into static assets before deploying.
• Ensure your configuration file (e.g., next.config.js or vite.config.ts) has the correct base path or asset optimization settings enabled.
• You will use a GitHub Action to automatically build and deploy your code every time you push a change.

🚀 Step 3: Activate GitHub Pages

Once your repository is ready, activate the hosting environment:
1. In your repository, click on the ⚙️ Settings tab.
2. In the left-hand sidebar under the "Code and automation" section, click Pages.
3. Under Build and deployment:
	• Source: Select Deploy from a branch.
	• Branch: Choose main (or master) and select the / (root) folder.
4. Click Save.
💡 Note: It may take 1 to 5 minutes for GitHub to provision your live site for the first time. Once successful, a live URL banner will appear at the top of the Pages settings page.

🔒 Step 4: Security and Custom Domains (Optional)


Enforce HTTPS

Always keep your portfolio secure. In the same Pages settings menu, scroll down to the Configure section and check the box for Enforce HTTPS. This secures your website traffic with an SSL certificate.

Custom Domains

If you purchased a personal domain (e.g., yourname.com) from a registrar like Namecheap, GoDaddy, or Google Domains:
1. Enter your domain name in the Custom domain field in your GitHub Pages settings.
2. Click Save. This automatically creates a CNAME file in the root of your repository.
3. Configure your domain registrar's DNS settings by pointing an A record or a CNAME record to GitHub's server IPs.

🔄 Updating Your Live Site

Whenever you make changes to your portfolio, you simply need to commit and push your code to GitHub:
bash
git add .
git commit -m "Feat: Add new project to portfolio timeline"
git push origin main
Use code with caution.
Within moments, GitHub Pages will automatically run a background build and update your live site without any downtime.