
# Getting Started

This guide explains how to install, configure, and test **Backdrop Theme Setup** on a Backdrop CMS website.

Backdrop Theme Setup is an experimental, JSON-driven setup library that allows theme developers to configure common website features through JSON files instead of writing custom PHP setup functions.

## 1. Requirements

Before getting started, make sure you have:

- A working Backdrop CMS installation.
- Access to the site's themes directory.
- Administrator permissions to manage themes and site configuration.
- The required Backdrop modules enabled for the operations you intend to test.
- A database backup if testing on a website containing existing content.

**Important:** This project is currently a proof of concept. Testing on a fresh local Backdrop installation is strongly recommended.

## 2. Download the Project

Clone the GitHub repository:

```bash
git clone https://github.com/shabib-m/backdrop_theme_setup.git
```

Alternatively, download the repository as a ZIP archive from GitHub.

Repository: https://github.com/shabib-m/backdrop_theme_setup

## 3. Install the Example Theme

Copy the project into your Backdrop installation's themes directory and name the theme folder:

```text
themes/backdrop_theme_setup/
```

The example theme should have the following structure:

```text
backdrop_theme_setup/
├── backdrop_theme_setup.info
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
        └── sample-images-and-files
```

Keep the example theme directory named `backdrop_theme_setup`. This name must match the theme's `.info` filename and theme-specific functions in `theme-settings.php`.

The reusable library retains its `theme_setup_` function prefix because it is designed to be shared across different Backdrop themes.

## 4. Enable the Theme

1. Sign in to Backdrop as an administrator.
2. Navigate to **Appearance** (`admin/appearance`).
3. Find **Backdrop Theme Setup**.
4. Enable the theme and set it as the default theme if required for testing.
5. Open the theme's appearance settings.

Direct settings URL:

```text
admin/appearance/settings/backdrop_theme_setup
```

You should see a **Theme setup** section containing several configuration groups.

## 5. Available Setup Operations

The theme settings page provides the following options:

| Settings group | Operation |
|---|---|
| Taxonomy settings | Import taxonomy terms |
| Content settings | Import sample content |
| Menu settings | Import menu links |
| Views settings | Update Views taxonomy filters |
| Layout settings | Apply layout settings |
| Layout settings | Configure layout blocks |
| Image styles | Flush selected image styles |

Each operation is optional.

You can select individual operations or execute several during the same form submission.

The setup checkboxes are intended as one-time actions rather than permanent theme configuration values.

## 6. Import Taxonomy Terms

Taxonomy terms are defined in:

```text
settings-content/taxonomy/terms.json
```

The library reads the JSON file and attempts to create the specified terms.

Before running the import:

- Ensure the required vocabularies already exist.
- Ensure the Taxonomy module is enabled.
- Check that the requested URL aliases are available.

To import the terms:

1. Open the theme settings page.
2. Expand **Taxonomy settings**.
3. Select **Import taxonomy terms**.
4. Click **Save configuration**.

The library checks for existing terms by name and vocabulary to avoid creating duplicates.

## 7. Import Sample Content

Sample content is defined in:

```text
settings-content/content/content.json
```

The content importer supports nodes and several common field types, including text, numbers, lists, taxonomy references, images, and files.

Before importing content:

1. Ensure the required content types exist.
2. Create any custom fields referenced in the JSON file.
3. Import the required taxonomy terms.
4. Place referenced sample files in `settings-content/files/`.

To run the import:

1. Expand **Content settings**.
2. Select **Import sample content**.
3. Click **Save configuration**.

The library creates nodes using the supplied configuration.

When a configured URL alias already exists, the current importer skips that content item rather than overwriting the existing alias.

**Note:** The importer does not currently maintain a separate registry of imported content. Avoid changing or deleting sample content repeatedly without reviewing the consequences.

## 8. Import Sample Files

Sample files are stored in:

```text
settings-content/files/
```

Files referenced by supported image and file fields are imported as managed files.

The library creates a destination under:

```text
public://theme-setup/backdrop_theme_setup/
```

The exact storage location depends on the theme machine name and file scheme.

Existing managed files at the same destination URI are reused.

To test image imports, ensure that the relevant content type has an image field and that the JSON configuration references the correct field name and filename.

## 9. Import Menu Links

Menu links are defined in:

```text
settings-content/menu/links.json
```

Before importing:

- Ensure the target menu exists.
- Check that internal paths and aliases are correct.
- Ensure any required destination pages are available.

To import links:

1. Expand **Menu settings**.
2. Select **Import menu links**.
3. Click **Save configuration**.

The library supports parent-child menu relationships and attempts to resolve parent links during import.

Existing links with the same menu, path, and title are skipped.

## 10. Update Views Taxonomy Filters

Views filter configuration is defined in:

```text
settings-content/views/filters.json
```

This operation resolves taxonomy term names to their actual term IDs and updates the corresponding Views filter configuration.

Before running this operation:

1. Enable Views and Taxonomy.
2. Ensure the required Views already exist.
3. Ensure the specified displays and filters exist.
4. Import the taxonomy terms referenced by the configuration.

To update the filters:

1. Expand **Views settings**.
2. Select **Update Views taxonomy filters**.
3. Click **Save configuration**.

The library updates the matching configuration and invalidates Views caches when changes are saved.

**Important:** This operation updates existing Views. It does not create Views automatically.

## 11. Apply Layout Settings

Layout settings are defined in:

```text
settings-content/layouts/settings.json
```

The current implementation can configure existing layouts, including:

- Layout template.
- Page title display.
- Page title settings.

To apply the configuration:

1. Expand **Layout settings**.
2. Select **Apply layout settings**.
3. Click **Save configuration**.

The target layouts must already exist in Backdrop.

The library saves layouts only when supported settings have changed.

## 12. Configure Layout Blocks

Block configuration is defined in:

```text
settings-content/layouts/blocks.json
```

The library supports:

- Adding blocks.
- Removing blocks by plugin identifier.
- Moving existing blocks between regions.
- Setting block positions.
- Applying supported block settings.

To configure blocks:

1. Ensure the required block plugins are available.
2. Confirm that the target layout and regions exist.
3. Select **Configure layout blocks**.
4. Click **Save configuration**.

The library processes block removals before additions and rebuilds layout caches when changes are saved.

**Caution:** Removing blocks by plugin identifier may affect multiple matching instances within the target layout. Review the JSON configuration before executing it on an existing website.

## 13. Flush Image Styles

The theme settings page also provides an interface for flushing image style derivatives.

Available image styles are loaded from Backdrop automatically.

To flush selected styles:

1. Open the image style settings group.
2. Select one or more image styles.
3. Click **Save configuration**.

Only the selected image styles are flushed.

This operation can be executed independently of content imports and does not require calling `backdrop_flush_all_caches()`.

## 14. Recommended Testing Order

For the initial proof-of-concept test, use the following order:

1. Install and enable the example theme.
2. Review the JSON configuration files.
3. Confirm the required vocabularies, content types, fields, Views, and layouts exist.
4. Import taxonomy terms.
5. Import sample content and files.
6. Import menu links.
7. Update Views taxonomy filters.
8. Apply layout settings.
9. Configure layout blocks.
10. Flush the required image styles.
11. Inspect the results through the Backdrop administration interface.

Running the operations separately makes it easier to identify configuration problems.

## 15. Troubleshooting

### Taxonomy terms are not imported

Check that the vocabulary exists and that the JSON file contains valid term definitions.

### Sample content is not imported

Verify the content type, custom field names, taxonomy references, and sample file paths.

Review Backdrop's log messages for additional details.

### Menu links are missing

Check the target menu, internal paths, and parent menu link configuration.

### Views filters are not updated

Verify that the View, display, filter, vocabulary, and taxonomy term exist.

### Layout blocks are not displayed

Check that the block plugin is available and that the configured region exists in the target layout template.

### Images are not displayed

Verify that the sample files were imported successfully and that the relevant image style exists. Try flushing the selected image style from the theme settings page.

## 16. Current Limitations

Backdrop Theme Setup is still experimental.

The current implementation has several limitations:

- It does not automatically create missing content types or field definitions.
- It does not automatically import complete Views configurations.
- Layout configuration operates on existing layouts.
- Some setup operations may modify existing site configuration.
- There is no automatic rollback mechanism.
- Additional validation and testing are needed before production use.

The project is intended to demonstrate a reusable setup approach and gather feedback from the Backdrop community.

## 17. Feedback and Contributions

Feedback, bug reports, and suggestions are welcome.

We are particularly interested in:

- Compatibility with existing Backdrop installations.
- Improving JSON validation and error handling.
- Making setup operations safer and more predictable.
- Reducing repetitive theme development work.
- Better integration with Backdrop Configuration Management.
- Determining whether the shared library should eventually become a contributed module.

**Repository:** https://github.com/shabib-m/backdrop_theme_setup

**Report issues:** https://github.com/shabib-m/backdrop_theme_setup/issues

**Backdrop CMS:** https://backdropcms.org/

---

*This documentation describes the experimental implementation. APIs, JSON structures, and setup behavior may change as the project evolves.*
