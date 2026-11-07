<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Backdrop Theme Setup</span></h1><p><strong><span>A reusable, JSON-driven setup library for Backdrop CMS themes.</span></strong></p><p><span>Backdrop Theme Setup is an experimental project designed to help theme developers provide a more complete, ready-to-use website experience without writing custom PHP setup functions for every theme.</span></p><p><span>The project uses JSON configuration files to define sample content, taxonomy terms, menu links, Views taxonomy filters, and Layout settings.</span></p><p><span>A shared PHP library processes these files using Backdrop CMS APIs.</span></p><p><span>The goal is to make theme development more accessible while taking advantage of Backdrop's built-in capabilities.</span></p><h2><span>Why This Project?</span></h2><p><span>Backdrop CMS already provides powerful features such as Views, Layouts, Field API, Taxonomy, and Configuration Management.</span></p><p><span>However, theme developers who want to provide a complete website experience often need to write additional PHP code to configure these features.</span></p><p><span>Backdrop Theme Setup explores a different approach:</span></p><p><strong><span>What if theme developers could describe their setup requirements using JSON files and let a reusable library handle the implementation?</span></strong></p><p><span>This approach aims to:</span></p><ul><li><p><span>Reduce repetitive PHP development.</span></p></li><li><p><span>Make theme setup easier for designers.</span></p></li><li><p><span>Encourage reusable configuration patterns.</span></p></li><li><p><span>Provide sample content and preconfigured layouts.</span></p></li><li><p><span>Use existing Backdrop APIs instead of introducing a separate configuration system.</span></p></li><li><p><span>Improve the experience of installing and configuring a new theme.</span></p></li></ul><h2><span>Features</span></h2><p><span>The current proof of concept includes:</span></p>
Feature | Description
-- | --
Taxonomy | Import terms into existing vocabularies
Sample Content | Create nodes with supported field values
File Import | Import sample images and files as managed files
Menu Links | Create menu links, including parent-child relationships
Views Filters | Resolve taxonomy term names to actual term IDs
Layout Settings | Configure existing layouts and page title settings
Layout Blocks | Add, remove, position, and configure blocks
Image Styles | Select and flush image style derivatives from theme settings

<p><span>These operations can be triggered through the theme's appearance settings.</span></p><h2><span>How It Works</span></h2><p><span>The project separates setup definitions from their implementation.</span></p><p><strong><span>JSON configuration files</span></strong><span> describe what should be configured.</span></p><p><strong><span>The shared PHP library</span></strong><span> handles the operations using Backdrop CMS APIs.</span></p><p><strong><span>Theme settings</span></strong><span> provide a user interface for selecting which setup operations to execute.</span></p><p><span>For example, a theme developer can define taxonomy terms in </span><code><span>settings-content/taxonomy/terms.json</span></code><span> without writing a separate taxonomy import function.</span></p><p><span>The same library can then be reused across different themes.</span></p><h2><span>Project Structure</span></h2><pre><code><span>theme_setup/
├── theme_setup.info
├── theme-settings.php
├── includes/
│   └── theme-setup.inc
└── settings-content/
    ├── taxonomy/
    │   └── terms.json
    ├── content/
    │   └── content.json
    ├── menu/
    │   └── links.json
    ├── views/
    │   └── filters.json
    ├── layouts/
    │   ├── settings.json
    │   └── blocks.json
    └── files/
        └── sample-images-and-files</span></code></pre><h2><span>Example: Importing Taxonomy Terms</span></h2><p><span>A theme developer can define taxonomy terms using a simple JSON file:</span></p><pre><code><span>{
  "terms": [
    {
      "vocabulary": "tags",
      "name": "Web Development",
      "description": "Articles and resources about web development.",
      "weight": 0,
      "path": "topics/web-development"
    },
    {
      "vocabulary": "tags",
      "name": "Web Design",
      "description": "Articles and resources about web design.",
      "weight": 1,
      "path": "topics/web-design"
    }
  ]
}</span></code></pre><p><span>The library reads the file, checks the existing vocabulary and terms, and creates missing terms.</span></p><p><span>This eliminates the need to write custom PHP code for each theme's taxonomy setup.</span></p><h2><span>Design Principles</span></h2><h3><span>1. Reusability</span></h3><p><span>The library should work with different Backdrop themes without requiring substantial changes to its PHP implementation.</span></p><h3><span>2. Simplicity</span></h3><p><span>Theme developers should be able to define common setup operations through readable JSON files.</span></p><h3><span>3. Use Backdrop APIs</span></h3><p><span>The project relies on existing Backdrop APIs for content, taxonomy, menus, Views, and Layouts.</span></p><h3><span>4. Avoid Unnecessary Changes</span></h3><p><span>Setup operations should minimize changes to unrelated site configuration and content.</span></p><h3><span>5. Optional Setup</span></h3><p><span>Users can sel</span></p></body></html><!--EndFragment-->
</body>
</html>