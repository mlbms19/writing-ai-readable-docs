# Writing AI-Readable Docs

By Lutfi Shoufi, Technical Writer  
Published December 28, 2026

**Summary:** This guide provides technical writers with best practices for structuring and writing AI-readable docs.

AI-accessible formats:

- [Overview of this guide in `llms.txt`](llms.txt)
- [Markdown version of this guide](index.md)

---

AI consumes docs differently than human readers. So, what works well for human readers may not always work for AI agents and large language models (LLMs).

While many traditional technical writing practices are already AI-ready, they should be supplemented with practices specific to how AI systems retrieve and process content.

Below are some tips to help you get started with writing AI-friendly docs. They’re not exhaustive but serve as a starting point for optimizing your docs for AI.

## Provide a Markdown (`.md`) version of each page

Most docs sites have traditionally been built using HTML and CSS and contain elements such as navigation bars, icons, and other interface components. While useful for human readers, these elements can introduce unnecessary noise when AI retrieves content.

AI systems have limits on how much information they can process at a time, measured in tokens (units of text). Providing a clean Markdown version of each page reduces this noise and makes relevant content easier for AI to process.

You don't have to replace your existing HTML docs. Instead, provide a clean Markdown version of each page alongside its HTML counterpart.

> To learn more about Markdown, go to: https://www.markdownguide.org/

## Add an `llms.txt` file to your docs

Picture a table of contents that acts as a structured overview of your docs. An `llms.txt` file performs a very similar function, except that it’s targeted at AI agents and LLMs that consume your docs.

An `llms.txt` file can contain the following components, presented in Markdown syntax:

- Site title
- Summary
- Base URL (optional)
- Additional context
- Section headings
- Resource links

Example:

```markdown
# Online Banking Help Center

> Documentation for personal banking customers using the online banking platform.

Base URL: https://example.com/docs/

This documentation covers personal banking accounts only. Business and corporate accounts are outside its scope.

## Account management

- [Open an account](open-account.md): Account registration requirements and instructions.
- [Update personal information](update-profile.md): Manage contact and profile information.

## Payments and transfers

- [Transfer money](transfer-money.md): Send money between bank accounts.
- [Pay a bill](pay-bill.md): Make and schedule bill payments.

## Security

- [Reset your password](reset-password.md): Recover access to your account.
- [Enable two-factor authentication](enable-2fa.md): Set up an additional layer of account security.
```

Place the `llms.txt` file in your site's root directory.

Although not all AI agents automatically look for an `llms.txt` file, it can help those that do – or those that are prompted to do so – locate and retrieve relevant content from your docs.

> To learn more about the `llms.txt` specification, go to: https://llmstxt.org/

## Include explicit markers for AI

Adding explicit markers to your pages can help AI navigate and interpret your docs. For example, placing a link to your `llms.txt` file near the top of each page makes it easier to discover, particularly when only part of the page is retrieved.

You can also use content type labels and metadata to provide additional context. For example, labelling a page with `Content Type: Troubleshooting Guide` can help AI understand that the page is intended to diagnose and resolve an issue.

## Write procedures that AI agents can execute

When writing how-to guides, account for the possibility that AI agents may be prompted to perform the documented tasks rather than simply explain them.

To make your procedures executable, provide clear actions and expected outcomes at key steps. This helps AI agents determine whether an action was successful and when to proceed to the next step.

### Good example

Select the **Add All Users** option. Verify that the “All users successfully added” confirmation message appears before proceeding.

### Poor example

Select the **Add All Users** option.

The good example provides a way for the AI agent to verify that a step was successful before proceeding.

The poor example specifies only the action to perform, leaving the AI with incomplete guidance.

## Write in self-contained chunks

Because of how AI retrieves information, organize your docs into self-contained chunks, each focused on a single topic. Each page and its sections should make sense when read independently.

If a section relies on information elsewhere in your docs, AI may miss important context and generate an incomplete response for the user.

### Good example

To add a new payee, click (or tap) the **New Payee** button. Enter the required payee details (payee name and account number), then click (or tap) the **Save** button.

### Poor example

To do this, click (or tap) **New Payee**. Enter the details mentioned above, then click (or tap) **Save**.

The good example explicitly states the task and the information required to complete it.

The poor example relies on context that may not be retrieved.

## Rethink your information architecture

Restructuring your existing docs for AI readers may require you to rethink your information architecture. As a starting point, consider:

- Organizing pages around distinct topics and tasks.
- Using distinct, descriptive page titles.
- Avoiding reliance solely on visual navigation to convey content hierarchy.
- Including clear cross-references to related topics.

### Good example

Security Configuration for Personal Banking Accounts

### Poor example

Security Configuration

The good example provides a descriptive, unambiguous page title that clearly establishes the scope of the content.

The poor example lacks specificity and may lead AI to retrieve irrelevant content or generate an incorrect or potentially harmful response.

## Complement visual aids with text

When using visuals such as screenshots or GIFs, provide accompanying text near each visual. Each screenshot should, for example, be accompanied by a descriptive caption. Also, provide alt text for all informative visuals throughout your docs.

Depending on the complexity of the visual, AI may not be able to extract all relevant information from it. All key information and procedural steps should therefore be presented in text as the primary medium.

### Good example

![New Payee form highlighting the Payee Name, Account Number, and optional Message fields, as well as the Save button.](images/new-payee.png)

**Caption:** Entering payee details in the **New Payee** form.

**Alt text:** New Payee form highlighting the Payee Name, Account Number, and optional Message fields, as well as the Save button.

### Poor example

![](images/new-payee.png)

**Caption:** None

**Alt text:** None

The good example provides both a descriptive caption and alt text, helping AI understand the purpose and contents of the screenshot even if it cannot interpret the image itself.

The poor example provides neither and relies entirely on the visual to convey information.

## Provide clear context

To reduce the risk of AI missing or misinterpreting the context of retrieved content, make the following explicit throughout your docs:

- Scope
- Intended audience
- Prerequisites
- Exceptions
- Limitations

Include a concise summary at the top of *each* page. This gives AI immediate context about what the page covers before it processes the detailed content.

## Use descriptive, hierarchical headings

Make your headings descriptive so AI can easily identify which sections are relevant to a query.

Another tip is to use *hierarchical* headings (`H1`, `H2`, `H3`, and so on) to break your content down into different levels. Each section should focus on a single topic, with related subtopics organized under its heading.

### Good example

```markdown
# Payments and transfers

## Bill payments

### Add a new payee
```

### Poor example

```markdown
# Payments, transfers, bill payments, and payee management
```

The good example organizes content into distinct topics and subtopics, making their relationships clear.

The poor example combines different topics under a single heading, making it harder for AI to identify the right section to retrieve.

## Organize content around distinct topics

Organizing your docs around distinct topics helps both AI and human readers locate relevant information.

Using the previous example, all information needed to add a new payee should be contained within the **Add a new payee** topic, rather than scattered across unrelated sections.

## Be clear and concise

Your writing should be clear and concise for both human readers and AI.

Given the limits on how much content AI can retrieve and process at a time, key information may be omitted when AI retrieves content from lengthy pages.

Keep your pages focused and don't assume that AI will infer context that may be obvious to a human reader.

### Good example

To explore more options, select **More Options**.

### Poor example

To explore more options for yourself, select **More Options**, which will display various options for you to review and decide which one is most ideal.

The good example communicates the same instruction in fewer words.

The poor example introduces unnecessary wording without adding meaningful information.

## Structure your content consistently

LLMs and AI agents can process information more effectively when it is well-structured. The same applies to docs – a good content structure helps AI parse and interpret your docs more accurately.

Many principles that apply to traditional technical writing also apply to writing docs for AI. These include:

- Using ordered lists for sequential steps.
- Using unordered lists for items that do not follow a specific sequence.
- Using terminology consistently.
- Providing clear signposting (e.g., Note, Warning, and Prerequisites).
- Using descriptive headings.
- Following the same content patterns for similar topics.

## Consider adding an FAQ section

Provide direct answers to frequently asked questions in a dedicated FAQ section.

This can help AI address common user queries without having to retrieve and piece together information from multiple pages.

## Test your docs for AI retrieval

Once your docs are published, test whether AI tools such as ChatGPT and Claude can locate and retrieve relevant content. Submit sample user queries and assess the responses for:

- **Accuracy:** Is the response accurate?
- **Completeness:** Is the response missing any key details?
- **Relevance:** Does the response address the query?
- **Faithfulness:** Is the response grounded in your docs?

> **Tip:** Depending on your organization's policies, you can also use approved AI tools to test how they interpret your docs before publishing them.

## Checklist

Use this checklist to review your docs for AI readiness:

- [ ] Provide a Markdown (`.md`) version of each page
- [ ] Add an `llms.txt` file to your docs
- [ ] Include explicit markers for AI
- [ ] Write procedures that AI agents can execute
- [ ] Write in self-contained chunks
- [ ] Rethink your information architecture
- [ ] Complement visual aids with text
- [ ] Provide clear context
- [ ] Use descriptive, hierarchical headings
- [ ] Organize content around distinct topics
- [ ] Be clear and concise
- [ ] Structure your content consistently
- [ ] Consider adding an FAQ section
- [ ] Test your docs for AI retrieval
