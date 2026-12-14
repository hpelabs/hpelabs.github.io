---
layout: page
title: "Lab Website Local Development and Publishing Guide"
sitemap: false
noindex: true
permalink: /install-instructions/
---


This guide explains how to set up your local development environment to build, edit, and publish updates to the **hpelabs.github.io** lab website.

It walks you through installing the required tools (Git and Docker) on a Windows machine, running the website locally using a Docker-based Jekyll environment, previewing your changes in real time, and publishing updates to GitHub.

Once configured, you will be able to:

- Clone the repository locally
- Preview lab guide changes instantly
- Edit content using VS Code
- Publish updates to the public website

The setup only needs to be completed once. After that, your workflow will be limited to pulling updates, editing content, and pushing changes.

## Installation Guide

### 1. Install Required Software

* Install **VS Code**: [https://code.visualstudio.com/docs/?dv=win64user](https://code.visualstudio.com/docs/?dv=win64user)
* Install **Git for Windows**:
  [https://github.com/git-for-windows/git/releases/download/v2.53.0.windows.1/Git-2.53.0-64-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.53.0.windows.1/Git-2.53.0-64-bit.exe)
* Install **Docker Desktop for Windows** (make sure the **WSL option** is enabled during installation):
  [https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe?utm_source=docker&utm_medium=webreferral&utm_campaign=docs-driven-download-win-amd64)

> **Restart your laptop** when prompted.


### 2. First Docker Launch

After restarting:

* Docker will automatically install **WSL** if it is not already installed.
* When Docker starts:

  * Accept the license agreement.
  * Skip the registration step.
  * Wait for the Docker engine to fully start.



### 3. Clone the Repository and Start Docker

1. Open **VS Code**.
2. Open a terminal inside VS Code (`View → Terminal`).
3. Navigate to the folder where you want to clone the website.
4. Run the following commands in **the VS Code terminal**:

    ```bash
    git clone https://github.com/hpelabs/hpelabs.github.io.git .

    docker build -t myjekyll:latest .

    docker run --rm -it -p 4000:4000 -p 35729:35729 -v "${PWD}:/srv/jekyll" myjekyll:latest
    ```

    [![]( {{ site.baseurl }}/assets/images/instructions/image-5.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-5.png){:class="img-800"}{: data-lightbox="gallery"}

    > **Tip:** Running Docker in the VS Code terminal keeps your workflow in a single environment and allows you to see logs and errors immediately.



### 4. Access the Website Locally

Once the Docker container is running, open your browser and go to [http://localhost:4000](http://localhost:4000)

You can now browse a live copy of the website locally.


> ⚠️ **Troubleshooting**
>
>{: .small-space}
>
> If the website does not load, replace `${PWD}` in the `docker run` command with the full path to your cloned repository, for example: `C:\Users\YourName\hpelabs.github.io`

### 5. Configure Git for GitHub

Before you can push edits, Git must be configured with your GitHub credentials.

> **Important:** Make sure you have shared your GitHub username with me so I can add you as a collaborator.

> **Note:** If you do not yet have a GitHub account, create one using your HPE email address.

#### Configure Git

Run the following commands in the VS Code terminal:

```bash
git config --global user.name "<github_user>"
git config --global user.email "<github_email>"
```

#### Run a first Push to force the authentication

After configuring Git, you can run a git push:

```bash
git push
```

A window will appear prompting you to authenticate with GitHub. Follow the instructions.

### 6. Sync Your Local Repository

Before editing, make sure your local repository is up to date:

```bash
git pull origin main
```

* This fetches the latest changes from GitHub and merges them into your local branch.

> **Tip:** Always pull before starting new edits to avoid conflicts.

You can also use **VS Code Source Control**:

1. Open the **Source Control** panel (`Ctrl + Shift + G`).
2. Click the **… → Pull** (or **Sync Changes** if you have local commits).

    [![]( {{ site.baseurl }}/assets/images/instructions/image-2.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-2.png){:class="img-600"}{: data-lightbox="gallery"}


### 7. Edit Your Lab Guide

* Open the markdown file of your lab guide, or create a new one using an existing guide as a template.
* Make the necessary edits to update or add your content.

> **Tip:** Each time you press **CTRL + S** (or **File** > **Save**), the website will automatically refresh in your browser.



### 8. Publish Your Changes Using VS Code Source Control

1. **Open Source Control** (`Ctrl + Shift + G`).
2. **Stage Your Changes**

   * Click the **+** icon next to individual files, or
   * Click **+ (Stage All Changes)** at the top.

3. **Provide a Commit Message**

   * Enter a meaningful commit message (e.g., "Updated COM Zero-Touch lab guide screenshots")

4. **Commit and Push Your Changes to GitHub**

   * Click **Commit & Push**.
   * Authenticate with GitHub if prompted.

    [![]( {{ site.baseurl }}/assets/images/instructions/image-3.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-3.png){:class="img-600"}{: data-lightbox="gallery"}

    > **⚠️ Remember**
    >
    >{: .small-space}
    >
    > Always pull the latest changes before editing and commit/push frequently.


[↑ Back to Top](#)



## Folder Structure

### Lab Guide Markdown Location

Lab guides must be created in `\_posts\<date>-<lab-title>.md`

Where:

- `<date>` format: `YYYY-MM-DD`
- `<lab-title>`: lab title **without spaces** (use -  instead)
- Example `\_posts\2026-02-16-PowerShell-COM-Zero-Touch.md`

    [![]( {{ site.baseurl }}/assets/images/instructions/image-1.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-1.png){:class="img-100pct"}{: data-lightbox="gallery"}

### Image Storage

All lab guide images must be stored in `\assets\images\HOLs\<lab-name>\`

> **Note:** Create a new `<lab-name>` folder in `\assets\images\HOLs\` for each lab guide to organize all related images. Use a clear, descriptive name that matches your lab guide title (e.g., `COM-ZeroTouch` for "HPE Compute Ops Management Zero-Touch Automation").

Example folder structure:
```text
\assets\images\HOLs\
                ├── COM-ZeroTouch\
                │   ├── banner.jpg
                │   ├── image1.png
                │   └── image2.png
                └── Proliant-Security\
                    └── ...
```


[↑ Back to Top](#)

## Markdown Edition

Markdown is a lightweight markup language used to format the lab guides on this website. It uses simple text-based syntax to create headings, lists, links, and formatted text that renders beautifully in a browser.

> ⚠️ **Markdown is Sensitive to Indentation**
>
>{: .small-space}
>
> Proper indentation is critical in Markdown. Incorrect spacing can break formatting, cause lists to fail, or prevent code blocks from rendering. Always pay careful attention to:
> - Spaces before list items (use consistent spacing: typically 2 or 4 spaces for nested lists)
> - Indentation within blockquotes and nested structures
> - Line breaks between different block elements
>
> When in doubt, preview your changes in the live browser to catch formatting issues immediately.


### Markdown Style Guide 

Follow these rules when editing lab guides:

- Use **heading levels 1-6** (`#` to `######`) with the following conventions for lab guides:

    | Level | Syntax | Usage |
    |-------|--------|-------|
    | H1 | `# text` | **Steps and top-level sections** — one per step (e.g., `# Task 1 - Install`) or top-level post-step sections (e.g., `# Summary`, `# Want more?`) |
    | H2 | `## text` | Tasks within a step (e.g., `## Step 1 - Onboard a server`) |
    | H3–H6 | `### text` … | Sub-sections within a task |

    > 💡 The page title is rendered automatically from the front matter `title:` field — do not add it as a `#` heading in the body.

    Example structure:

    ```text
    # Task 1 - Onboarding devices
    ## Step 1 - Onboard one server
    ## Step 2 - Set device location and tags

    # Task 2 - Configure settings
    ## Step 1 - Apply firmware policy
    ```

    - The table of contents is automatically generated by Jekyll from the headings in your page.

      [![]( {{ site.baseurl }}/assets/images/instructions/image-7.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-7.png){:class="img-900"}{: data-lightbox="gallery"}

- Use bullet points (`-` or `*`) for lists; use numbered lists (`1.`, `2.`) for sequential steps.

    ```text
    1. The first step is to install the library on your Windows virtual machine.
    2. Type `Y` when prompted and press Enter to continue with the installation
    ```

- Use **bold** for UI elements, file names, and important terms using `**text**`.

- Use **code blocks** (triple backticks ```` ``` ````) for commands and code snippets. Specify the language type: ```` ```bash ```` , ```` ```powershell ```` , ```` ```text ```` , or ```` ```yaml ````.

    - Supported language types: `bash`, `shell`, `powershell`, `text`, `yaml`, `json`, `markdown`, `python`, `javascript`, `typescript`, `html`, `css`, `xml`. If a language isn’t recognized, use `text` as fallback.
    - Syntax:
        
        <pre><code>
        ```bash
        git clone https://github.com/example/repo.git
        ```
        </code></pre>   
    - **Disabling the Copy button** — By default, every code block displays a **Copy** button. To suppress it for a block that lab users should **not** execute (e.g., reference-only commands, output examples, or informational snippets), add `{: .no-copy}` on the line immediately after the closing triple backticks:

        <pre><code>
        ```powershell
        $SubscriptionKey = Get-HPEGLSubscription ...
        ```
        {: .no-copy}
        </code></pre>

        This also works for an entire blockquote containing multiple code blocks — place `{: .no-copy}` after the last `>` line of the blockquote (at the same indentation level as the blockquote itself):

        ```markdown
        > Here are some reference commands (do not run):
        > ```powershell
        > Get-HPECOMServer -Region $Region
        > ```
        > ```powershell
        > Get-HPEGLDevice
        > ```
        {: .no-copy}
        ```

        > 💡 **Tip**
        >
        >{: .small-space}
        >
        > Use `{: .no-copy}` for commands provided for illustration only — such as Secure Gateway examples, environment-specific snippets, or expected output samples — to prevent lab users from accidentally running them.

    - **Highlighting text inside a code block** — Markdown code blocks (triple backticks) display their content literally, so you cannot highlight part of it. To highlight a value that lab users must replace (e.g., a tenant ID or company name), write the code block in HTML and wrap the text with `<mark>...</mark>`:

        ```html
        <div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>https://<mark>&lt;your-company&gt;</mark>.okta.com/.well-known/openid-configuration</code></pre></div></div>
        ```

        instead of:

        ```text
        https://<your-company>.okta.com/.well-known/openid-configuration
        ```

        Output:

        <div class="language-plaintext highlighter-rouge"><div class="highlight"><pre class="highlight"><code>https://<mark>&lt;your-company&gt;</mark>.okta.com/.well-known/openid-configuration</code></pre></div></div>

        > 💡 **Tip**
        >
        >{: .small-space}
        >
        > Keep the whole HTML block on a single line, and escape `<` and `>` as `&lt;` and `&gt;` inside the `<code>` element, otherwise the browser treats them as HTML tags.
        
- Use **inline code** (backticks ````` `text` `````) for variables, paths, and terminal commands within text. For example: `$variable`

- Use **blockquotes** (`>`) for tips, warnings, and important notes.
    - Add emojis for visual clarity, see [Emoji Reference Guide](#-emoji-reference-guide):
        - ⚠️ for warnings
        - ℹ️ for information
        - 💡 for tips
        - ✅ for success/checkmarks
        
    - For better line break rendering in blockquotes, use `{: .small-space}`:
        
        ```markdown
        > ⚠️ **Important note**
        >
        >{: .small-space}
        >
        > Your content here with proper spacing.
        ```     
        
        [![]( {{ site.baseurl }}/assets/images/instructions/image-6.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-6.png){:class="img-100pct"}{: data-lightbox="gallery"}

- Use **color** for emphasis on critical actions. In standard Markdown, there is no native color syntax. However, you can use `<span style="color:red">IMPORTANT</span>: Please note...` to return <span style="color:red">IMPORTANT</span>: Please note...
    

- Use **underline** for emphasis on critical terms (e.g., <u>IMPORTANT</u>).
    - In standard Markdown, there is no native underline syntax. However, you can use `**<u>IMPORTANT</u>: Please note...**` to return **<u>IMPORTANT</u>: Please note...**

- Always add back to top links before each level 1 or 2 heading using: `[↑ Back to Top](#)`

    [![]( {{ site.baseurl }}/assets/images/instructions/image-9.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-9.png){:class="img-800"}{: data-lightbox="gallery"}

- To add a line across the page, you can use: `***`, it will display like:

    [![]( {{ site.baseurl }}/assets/images/instructions/image-8.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-8.png){:class="img-100pct"}{: data-lightbox="gallery"}

- Table can be defined using:

    ```text
    | Team Name & Number | HPE iLO7 FQDN | Username | Default Factory Password |
    |---|---|---|---|
    | **Team-01** | hol1-ilo.local | Administrator | whatever |
    | **Team-02** | hol2-ilo.local | Administrator | whatever |
    | **Team-03** | hol3-ilo.local | Administrator | whatever |
    ```
    Output:

    | Team Name & Number | HPE iLO7 FQDN | Username | Default Factory Password |
    |---|---|---|---|
    | **Team-01** | hol1-ilo.local | Administrator | whatever |
    | **Team-02** | hol2-ilo.local | Administrator | whatever |
    | **Team-03** | hol3-ilo.local | Administrator | whatever |

    **Wider first column:** all columns have the same width by default. When the first column holds long text, such as a command or a setting name, add a `{: .col1-NN}` line right after the table, where `NN` is the percentage of the table width given to the first column (from `5` to `90`, in steps of 5):

    ```text
    | Part of the command | Meaning |
    |---|---|
    | `-e COM_CLIENT_SECRET_FILE=...` | The file that holds your Client Secret. |
    {: .col1-40}
    ```

    > 💡 **Tip**
    >
    >{: .small-space}
    >
    > Indent the `{: .col1-40}` line like the table itself, for example 4 spaces when the table is inside a numbered step. For another width, edit the `@for` loop in `assets/css/style.scss`.
    >
    > The same widths exist for columns 2 to 4 with `{: .col2-NN}`, `{: .col3-NN}` and `{: .col4-NN}`. You can combine several on one line, for example `{: .col1-20 .col2-30}`; the remaining columns share the rest of the width.


- Always include photos with proper formatting when inserting images (see "[Adding Images in Markdown](#-adding-images-in-markdown)" section).

[↑ Back to Top](#)

### Step Progress Badge

Each numbered step in a lab guide can display a **step progress badge** showing the step number and an estimated reading/completion time.

The badge is placed **directly below** the `# Task N` heading using:

```markdown
# Task 6 - Configuration of Compute Ops Management

<p class="step-meta">(Task 6 of 12) ⏱️ ~9 min</p>
```

Which renders as a styled badge like:

[![]( {{ site.baseurl }}/assets/images/instructions/image-10.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-10.png){:class="img-100pct"}{: data-lightbox="gallery"}

**Important rules:**

- The `<p class="step-meta">` element **must immediately follow** the `# Task N` heading with no blank line between them.
- The static time value (e.g., `~9 min`) you write in the markdown serves as a **fallback** when JavaScript is disabled.
- The time is **automatically recalculated** at page load based on the word count of the step section (at 140 words/minute). You do not need to manually maintain an accurate value.
- Use the format `(Task X of Y) ⏱️ ~N min` to keep badge styling consistent across all lab guides.


[↑ Back to Top](#)

### Glossary Term Popups

A term in a lab guide can show its definition in a small popup when readers hover over it, focus it with the keyboard, or click or tap it. 

[![]( {{ site.baseurl }}/assets/images/instructions/image-11.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-11.png){:class="img-100pct"}{: data-lightbox="gallery"}

The page does not move, so readers keep their place. Close the popup by moving the pointer away, clicking elsewhere, or pressing **Escape**.

The definitions come from a glossary table in the same page, so each definition is written only once.

1. Add a `# Glossary` section to your lab guide, usually near the end, with one table row per term. Start the first cell of each row with an anchor whose `id` begins with `g-`:

    ```markdown
    # Glossary

    | Term | Meaning |
    |---|---|
    | <span id="g-itsm"></span>**ITSM** | IT Service Management. The tools, such as ServiceNow or Jira, that teams use to track incidents as tickets. |
    | <span id="g-relay"></span>**Relay** | The public HTTPS endpoint that receives COM webhooks and puts each event on the queue. |
    {: .col1-20}
    ```

    The popup shows the text of the first cell as its title and the second cell as the definition. Formatting such as `code` and **bold** is kept.

2. In the text, link the **first use** of the term to its anchor, like any in-page link:

    ```markdown
    The project routes COM events to [ITSM](#g-itsm) tools through a [Relay](#g-relay) hosted in Azure.
    ```

    The link is shown with a dotted underline and opens the popup instead of jumping to the glossary.

**Important rules:**

- The anchor `id` must start with `g-`, be unique in the page, and use lowercase letters and hyphens, for example `g-shared-secret`. Links to other anchors, such as `#task-2`, keep working as normal jumps.
- Each anchor must be in the **first cell** of a table row that has the definition in its **second cell**. A link whose anchor is not found that way stays a normal link to the glossary.
- Link only the first use of each term, so the text does not get crowded with underlined words.
- Without JavaScript, the links still jump to the glossary entry.

> 💡 **Tip**
>
>{: .small-space}
>
> The `COM-Events-to-AI-Investigation` lab guide is a complete example: its `# Glossary` section and the term links in the Introduction and Lab Objectives.


[↑ Back to Top](#)

### "You Are Here" Strip

In a lab guide with several components, a **You are here** strip at the top of a section shows the whole pipeline with the components of that section highlighted, and where the reader works.

1. In the front matter, list the steps of your pipeline, separated by commas:

    ```yaml
    where_path: "COM,Relay,Queue,Shim,Mattermost,GitHub Issues"
    ```

2. At the top of a section, just below its heading, add the strip and list the steps to highlight in `at`. Use the exact names of `where_path`:

    ```liquid
    {% raw %}{% include where.html at="Shim,Mattermost" work="the **Shim** tab of the Windows Terminal" %}{% endraw %}
    ```

    | Parameter | Meaning |
    |---|---|
    | `at` | The steps to highlight, separated by commas. |
    | `work` | Optional. Where the reader works in this section. Markdown is allowed. |
    | `path` | Optional. Another list of steps for this strip only, for example `path="Bruno,COM,Relay"`, or another front matter value such as `path=page.where_path_task3`. |
    {: .col1-20}

**Important rules:**

- Leave a blank line before and after the `{% raw %}{% include %}{% endraw %}` line.
- A name in `at` that is not in the path is ignored, so check the spelling if a step is not highlighted.

> 💡 **Tip**
>
>{: .small-space}
>
> For a bigger picture at the start of each task, add a Mermaid diagram with `mermaid: true` in the front matter and a `<div class="mermaid">` block. Write `<br>` and other HTML tags in node labels as `&lt;br&gt;`, otherwise the browser removes them before Mermaid reads the diagram. The `COM-Events-to-AI-Investigation` lab guide has an example at the start of each task.


[↑ Back to Top](#)

### Power Action Tracker

When readers power a server off and on several times, a **⚡ Power action N of M** strip at each power step shows which action they are on, the ones already done, and the server state before and after the step.

1. In the front matter, list the power actions in order:

    ```yaml
    power_steps: "OFF,ON,OFF,ON,OFF,ON"
    ```

2. Below the step that asks for a power action, add the strip with the number of that action. It can be indented inside a numbered step:

    ```liquid
    5. Power off your server again from Compute Ops Management.

       {% raw %}{% include power.html step=3 %}{% endraw %}
    ```

**Important rules:**

- Number the actions from `1`, in the order of `power_steps`. When you add or remove a power action in the guide, update `power_steps` and the `step` numbers that follow.
- Add a table at the start of the task that lists each action and its expected result, so readers can see the whole sequence. The `COM-Events-to-AI-Investigation` lab guide has an example at the start of Task 2.


[↑ Back to Top](#)

### Adding Images in Lab Guides

Always use the following format when inserting images

(includes border styling, zoom capability, and size control):

```markdown
[![]( {{ site.baseurl }}/assets/images/HOLs/COM-ZeroTouch/image7.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/HOLs/COM-ZeroTouch/image7.png){:class="img-500"}{: data-lightbox="gallery"}
```

Supported Image Sizes in {:class="img-xxx"}:

- `img-300`
- `img-400`
- `img-500`
- `img-600`
- `img-700`
- `img-800`
- `img-900`
- `img-1000`
- `img-100pct` (full width)

**Custom width without a class:** for a one-off size that has no class (for example 650 px), skip `{:class="img-xxx"}` and add a `style` attribute inside the inner `{: ... }` block, next to `.bordered-image-thin`:

```markdown
[![]( {{ site.baseurl }}/assets/images/HOLs/COM-ZeroTouch/image7.png){: .bordered-image-thin style="width:650px; max-width:100%; height:auto"}]( {{ site.baseurl }}/assets/images/HOLs/COM-ZeroTouch/image7.png){: data-lightbox="gallery"}
```

> 💡 **Tip**
>
>{: .small-space}
>
> Keep `max-width:100%` so the image never overflows on small screens, and do not combine an `img-xxx` class with an inline `style` on the same image. Prefer the classes for common sizes so the guides stay consistent.


[↑ Back to Top](#)

### Mandatory Markdown Metadata (Front Matter)

The first section of every lab guide markdown file must contain metadata.

This section is mandatory and controls how the website displays your lab.

```yaml
---
layout: post
title: "HPE Compute Ops Management Zero-Touch Automation"
image: /assets/images/HOLs/COM-ZeroTouch/banner.jpg
post_end_promo: <i><b>Continue your journey with more HPE Compute Technical Enablement Hands-on Labs for infrastructure, security, technologies, and solutions.</b></i>
excerpt: Learn to automate HPE server lifecycle management using the HPE Compute Ops Management PowerShell module—from workspace provisioning and device onboarding to policy enforcement, compliance monitoring, and sustainability insights within HPE GreenLake.
last_modified_at: 2026-06-29
tags: 
  - greenlake
  - com 
  - scripting
room: 2 # Set to 1 or 2
collapsible: true
collapsible_expanded: true
exclude: false
hide_read_time: false
---
```

Metadata Fields Explained:

<details markdown="1">
<summary><strong>collapsible</strong></summary>

Set to `true` to make every top-level section (each `# heading`) collapsible. Click a heading to open or close its section. Sub-headings (`##` and below) stay inside their parent section, and anchor links (such as the table of contents) automatically open the section they point to.

```yaml
collapsible: true   # Each # section can be collapsed
```

Leave unset (or omit entirely) to keep the page fully expanded with no collapse behavior.

</details>

<details markdown="1">
<summary><strong>collapsible_expanded</strong></summary>

Used together with `collapsible: true`. Set to `true` to load the page with every section **open**. When omitted or `false`, all sections start **collapsed**.

```yaml
collapsible: true
collapsible_expanded: true   # Sections are open on page load
```

> 💡 **Tip**
>
>{: .small-space}
>
> Start collapsed for long lab guides so attendees can see all the tasks at a glance and open only the one they are working on. Start expanded if you prefer the standard reading experience but still want the option to collapse sections.

</details>

<details markdown="1">
<summary><strong>excerpt</strong></summary>

Adds a short introduction displayed on the homepage.

</details>

<details markdown="1">
<summary><strong>exclude</strong></summary>

Set to `true` to remove a post from all listing pages (homepage, room pages, and demos page) without deleting the file. The page itself remains accessible via its direct URL.

```yaml
exclude: true   # Hidden from all listings
```

</details>

<details markdown="1">
<summary><strong>hide_read_time</strong></summary>

Set to `true` to suppress the estimated read time shown on the homepage card for this lab.

```yaml
hide_read_time: true
```

</details>

<details markdown="1">
<summary><strong>image</strong></summary>

Banner image displayed:

- In the header of your lab guide
- On the homepage preview card

[![]( {{ site.baseurl }}/assets/images/instructions/image-4.png){: .bordered-image-thin}]( {{ site.baseurl }}/assets/images/instructions/image-4.png){:class="img-800"}{: data-lightbox="gallery"}

</details>

<details markdown="1">
<summary><strong>last_modified_at</strong></summary>

Set the date a lab guide was last updated. When this date is **later** than the publication date (derived from the file name `YYYY-MM-DD`), an **Updated** date is automatically displayed in two places:

- On the **homepage** card, next to the publication date — e.g. `Feb 16, 2026 [Updated: Jun 22, 2026]`
- At the **top of the lab guide**, just below the title — e.g. `Updated: Jun 22, 2026`

```yaml
last_modified_at: 2026-06-22   # Use YYYY-MM-DD format
```

> 💡 **Tip**
>
>{: .small-space}
>
> Update this field whenever you make meaningful changes to a published lab guide so attendees can see at a glance that the content is current. If omitted (or not later than the publication date), no **Updated** date is shown.

</details>

<details markdown="1">
<summary><strong>post_end_promo</strong></summary>

Adds a final promotional line at the end of your lab guide.

</details>

<details markdown="1">
<summary><strong>room</strong></summary>

At events like **HPE Tech Jam**, lab sessions are typically split across two rooms, each running a different set of labs. The `room` field lets you assign each lab guide to a room so attendees can quickly find the labs available in their room.

The **homepage** ([https://hpelabs.github.io](https://hpelabs.github.io)) always shows all available labs, while two dedicated room pages show only the labs assigned to that room:

- **Room 1**: [https://hpelabs.github.io/room-1/](https://hpelabs.github.io/room-1/)
- **Room 2**: [https://hpelabs.github.io/room-2/](https://hpelabs.github.io/room-2/)

To assign a lab to a room, set `room: 1` or `room: 2` in its front matter. Leave it empty to keep the lab on the homepage only.

```yaml
room: 1   # Room 1 only
room: 2   # Room 2 only
room:     # Not assigned to any room (homepage only)
```

</details>

<details markdown="1">
<summary><strong>tags</strong></summary>

Keywords that categorize your lab guide. Tags are displayed in two places:

- On the **homepage** card, after the date and read time
- At the **top of the lab guide**, just below the title

Each tag is rendered as a **clickable link**. Clicking a tag runs a site search (`/search/?q=<tag>`) that lists every lab guide sharing that tag — making it easy for attendees to discover related labs.

Define tags as a YAML list (one per line, indented with two spaces and a dash):

```yaml
tags:
  - greenlake
  - powershell
  - automation
```

> 💡 **Tip**
>
>{: .small-space}
>
> Use lowercase, single-word tags and reuse the same tags across related labs so the search groups them together. Avoid spaces in a tag (use `secure-gateway` rather than `secure gateway`). Leave the field empty (`tags:`) if the lab has no tags.

</details>

<details markdown="1">
<summary><strong>type</strong></summary>

Set to `demo` to assign a post to the **Demos** page instead of the labs homepage and room pages. Demo posts are automatically excluded from the labs homepage.

```yaml
type: demo   # Shows on the Demos page, hidden from labs homepage and room pages
```

Leave unset (or omit entirely) for regular lab guides.

</details>

<br>
[↑ Back to Top](#)

### Generating a Banner Image

You can use Google Gemini to generate your own banner image.

Example prompt:

> Generate a photorealistic image of [subject].
> 
> 
> Shot with a DSLR camera, 50mm lens, natural lighting, high dynamic range, ultra-detailed, realistic skin texture, sharp focus.
> 
> Export as JPEG with high compression, optimized for web.
> 
> Target file size under 300 KB and sized 1920 x 1282.
> 

After generation:

- Save the file as `banner.jpg`

- Store it in `\assets\images\HOLs\<lab-name>\`


[↑ Back to Top](#)

### Emoji Reference Guide

Here is a list of Emoji you can use to improve your lab guide:

#### Severity & Status

| Emoji | Meaning / Usage |
|-------|-----------------|
| ⚠️ | Warning, caution, potential risk |
| ⛔ | Forbidden, access denied, not allowed |
| ❌ | Error, failure, invalid action |
| 🛑 | Stop immediately, critical halt |
| ℹ️ | Information, guidance, reference |
| 🔔 | Alert/notification, attention needed |
| 🚧 | Work in progress, maintenance window |
| 📝 | Note, annotation, manual step |

#### General Documentation

| Emoji | Meaning / Usage |
|-------|-----------------|
| ✅ | Completed tasks, success, confirmation |
| 🎯 | Goals, objectives, focus |
| 📌 | Important note, pinned item |
| 💡 | Idea, tip, insight |
| 🔍 | Search, analysis, review |
| 🛠️ | Configuration, troubleshooting |
| 🚀 | Launch, progress, innovation |
| 📂 | Documentation, files |
| 🖥️ | Technical topics, systems |
| 🔒 | Security, privacy, protection |
| ✨ | Tip |

#### Process & Workflow

| Emoji | Meaning / Usage |
|-------|-----------------|
| ⏳ | Pending, waiting, in progress |
| 🔄 | Refresh, retry, synchronization |
| ▶️ | Start, play, begin process |
| ⏹️ | Stop process, end task |
| 📤 | Upload, send, outbound action |
| 📥 | Download, receive, inbound action |
| 🗂️ | Organize, categorize, workflow steps |
| 🔁 | Repeat, loop, recurring process |

[↑ Back to Top](#)
