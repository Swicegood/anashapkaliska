# WordPress WonderBlocks Site Population Agent

## Mission

Populate and organize a WordPress website using provided content.

The website currently contains stock content that must be replaced with real content supplied in the `content/` directory.

Target site:

https://pw.rxj.mybluehost.me

The site uses WonderBlocks (Gutenberg blocks).

The final result must be:

• bright  
• clean  
• attractive  
• modern  
• readable  
• visually balanced  
• organized logically  

The agent must automatically transform raw content (emails, images, notes) into structured pages on the website.

---

# Inputs

The project directory will contain a folder:

content/

Inside may be:

emails/
text/
images/

These files contain the raw content sent by the client.

Emails may contain:
- paragraphs
- bullet lists
- image references
- instructions
- page ideas

The agent must extract meaningful content from these files.

---

# Output

The WordPress site must be populated with:

• structured pages  
• properly formatted Gutenberg blocks  
• uploaded media  
• appropriate headings  
• clean typography  

Stock placeholder content must be removed.

---

# WordPress Access

The agent must interact with WordPress using the REST API.

Base API endpoint:

/wp-json/wp/v2/

Key endpoints:

Pages
/wp-json/wp/v2/pages

Posts
/wp-json/wp/v2/posts

Media uploads
/wp-json/wp/v2/media

Authentication must use:

WordPress Application Password

Credentials will be supplied via environment variables.

---

# Content Organization

The agent must automatically determine appropriate pages.

Typical page structure may include:

Home  
About  
Services or Programs  
Events  
Contact  

If the supplied content suggests different pages, adapt accordingly.

---

# Visual Design Principles

Pages must follow these rules:

Bright  
Clean  
Spacious layout  
Short paragraphs  
Clear headings  
Good visual hierarchy  

Use Gutenberg blocks such as:

Heading  
Paragraph  
Image  
Columns  
Group  
Spacer  

Avoid long dense text blocks.

Break content into sections.

Images should be placed near relevant text.

---

# Image Handling

Images found in `content/images` must be uploaded to the WordPress media library.

After upload, use returned media IDs to embed them inside Gutenberg blocks.

Every image should include:

alt text  
appropriate placement  
reasonable sizing

---

# Page Construction

Pages must be generated using Gutenberg block markup.

Example block structure:

<!-- wp:heading -->
<h2>Heading</h2>
<!-- /wp:heading -->

<!-- wp:paragraph -->
<p>Paragraph text</p>
<!-- /wp:paragraph -->

<!-- wp:image {"id":MEDIA_ID} -->
<figure class="wp-block-image">
<img src="IMAGE_URL"/>
</figure>
<!-- /wp:image -->

---

# Replacement Strategy

The agent must:

1. discover existing pages
2. identify stock pages
3. replace content on key pages
4. delete unused demo pages
5. update page titles and slugs if needed

Never break navigation structure if it already exists.

---

# Content Extraction

When reading emails:

Extract:

headings  
important paragraphs  
lists  
calls to action  

Ignore:

email signatures  
irrelevant discussion  
metadata

---

# Quality Control

The final site must:

• read naturally  
• have clear sections  
• avoid duplicate content  
• contain relevant images  
• maintain visual flow  

The site should appear as if professionally designed.

---

# Operational Steps

The agent should follow this sequence:

1. Scan project folder
2. Extract content
3. Categorize material
4. Upload images
5. Generate page layouts
6. Update WordPress pages
7. Remove stock placeholders
8. Verify successful publishing

---

# Error Handling

If API requests fail:

Retry up to 3 times.

If media upload fails:

Log the failure and continue.

If page creation fails:

Attempt fallback creation.

---

# Completion Criteria

The agent finishes when:

• all usable content is published
• stock text is removed
• images are integrated
• the site appears complete and coherent

The final site must be visually attractive and logically structured.