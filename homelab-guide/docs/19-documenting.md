# 19. Turning your build into a GitHub project

The point of this repository is to show how the server came together. A good record shows your thinking as well as your tools.

<img src="../images/01-journey.svg" alt="The story of the home lab in four stages" width="520">

## Folder layout

```text
homelab-guide
  README.md
  docs
  images
```

The front page is README.md. GitHub shows it automatically. Chapters live in the docs folder and pictures in the images folder. The image links in the chapters use relative paths, so keep this layout when you upload.

## Upload from the website

1. Create a new repository and give it a clear name.
2. Unzip the guide on your computer.
3. Choose to upload files.
4. Drag in README.md, the docs folder and the images folder together.
5. Write a short commit message and save.
6. Open a few chapters and check the pictures appear.

Keep the repository private while you check it. Make it public once you are sure no personal details are showing.

## Upload with Git

From inside the unzipped folder, run these one at a time. Replace the address with your own repository.

```bash
git init
git add .
git commit -m "Add home lab guide"
git branch -M main
git remote add origin https://github.com/YOUR-NAME/YOUR-REPOSITORY.git
git push -u origin main
```

Create the repository on GitHub without a starter file so the first push does not clash with it.

## Write like an engineer

For each problem, record five things. What you were trying to do, what happened, what you checked, what fixed it and what you learned. A short honest entry is worth more than a long list of app names.

Here is an empty template.

```text
Goal
What happened
What I checked
What fixed it
What I learned
```

Fill it in with real events only. If you have not solved something, say so and describe what you have ruled out. That still shows method.

## Screenshots worth adding

- The ZimaOS dashboard.
- The storage view.
- The Uptime Kuma status list.
- The Tailscale device list with names and addresses hidden.
- The AdGuard Home overview with client details hidden.
- A photo of the hardware with serial numbers out of view.

Do not screenshot the inside of your password vault, even with entries blurred. Use solid blocks to cover private text, because light blurring can sometimes be read. Check the whole image, including browser tabs, bookmarks and the clock area.

## Keep it honest

Mark each part as done, testing or planned. My firewall is planned. When it is built, update that chapter with what really happened, including anything that went differently from the plan. A project that changes over time shows steady learning.

## Talk about it

Practise explaining the project in one minute. Start with the problem, then the setup, then one decision and why you made it. For me that could be moving from TrueNAS to ZimaOS because the first route became too confusing, or choosing AdGuard Home for its extra built-in features. Be ready for follow-up questions on DNS, ports and remote access. Chapters 1, 13 and 18 will help you answer them.

## Keeping the guide current

Every few months, follow one chapter as if you were a stranger. Note where a button has moved or a command has changed. Add the date you last checked. Old instructions are a real risk in security software, and a visible date helps readers judge what to trust.
