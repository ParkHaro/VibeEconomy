# .claude Documentation System

A bilingual (English/Korean) documentation management system for VibeEconomy project using Claude Code.

## 📁 Structure

```
.claude/
├── commands/           # Claude Code slash commands
│   ├── en/            # English commands
│   └── ko/            # Korean commands
├── docs/              # Project documentation
│   ├── en/            # English documentation
│   │   ├── architecture/
│   │   ├── guides/
│   │   └── api/
│   ├── ko/            # Korean documentation
│   │   ├── architecture/
│   │   ├── guides/
│   │   └── api/
│   └── _meta/         # Document metadata
│       ├── index.json
│       └── links.json
├── prompts/           # Custom prompts
│   ├── en/
│   └── ko/
├── templates/         # Document templates
│   ├── document.md
│   └── api-reference.md
├── config.json        # System configuration
└── README.md          # This file
```

## 🚀 Quick Start

### Creating a New Document

1. Copy a template from `templates/`:
   ```bash
   cp .claude/templates/document.md .claude/docs/en/guides/my-new-doc.md
   ```

2. Update the frontmatter metadata:
   ```yaml
   ---
   id: my-new-doc
   title:
     en: "My New Document"
     ko: "내 새 문서"
   category: guides
   tags: [example, guide]
   version: 1.0.0
   created: 2025-10-24
   updated: 2025-10-24
   linked_docs: []
   translations:
     en: docs/en/guides/my-new-doc.md
     ko: docs/ko/guides/my-new-doc.md
   ---
   ```

3. Write your content

4. Create the Korean translation:
   ```bash
   cp .claude/docs/en/guides/my-new-doc.md .claude/docs/ko/guides/my-new-doc.md
   ```

5. Translate the Korean version

### Document Frontmatter

Every document must include YAML frontmatter with the following fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | Yes | Unique document identifier |
| `title.en` | string | Yes | English title |
| `title.ko` | string | Yes | Korean title |
| `category` | string | Yes | Document category (architecture/guides/api) |
| `tags` | array | No | Document tags |
| `version` | string | Yes | Document version |
| `created` | date | Yes | Creation date (YYYY-MM-DD) |
| `updated` | date | Yes | Last update date (YYYY-MM-DD) |
| `linked_docs` | array | No | Related document IDs |
| `translations` | object | Yes | Paths to language versions |

## 📝 Templates

### Available Templates

1. **document.md**: General purpose documentation template
2. **api-reference.md**: API endpoint documentation template

### Using Templates

```bash
# Create a new guide
cp .claude/templates/document.md .claude/docs/en/guides/new-guide.md

# Create a new API reference
cp .claude/templates/api-reference.md .claude/docs/en/api/new-api.md
```

## 🌐 Bilingual Management

### Translation Workflow

1. Write the primary document in English
2. Create the Korean version by copying the file structure
3. Translate the content while keeping the same frontmatter structure
4. Ensure both `translations` fields point to the correct files
5. Keep version numbers synchronized

### Best Practices

- Always update both language versions together
- Use the same document ID for both versions
- Keep the same file structure in both `en/` and `ko/` directories
- Update the `updated` field when making changes
- Cross-link related documents in both languages

## 🔗 Link Management

### Internal Links

Use relative paths for internal documentation links:

```markdown
See [Architecture Guide](../architecture/project-architecture.md)
```

### Cross-Language Links

Reference the corresponding document in the other language:

```markdown
[한국어 버전](../../ko/guides/getting-started.md)
[English Version](../../en/guides/getting-started.md)
```

### Document References

Use the `linked_docs` field in frontmatter to establish document relationships:

```yaml
linked_docs: [getting-started, api-overview, deployment-guide]
```

## ⚙️ Configuration

Edit `.claude/config.json` to customize the documentation system:

```json
{
  "languages": {
    "default": "en",
    "supported": ["en", "ko"]
  },
  "documentation": {
    "categories": ["architecture", "guides", "api"]
  },
  "validation": {
    "require_metadata": true,
    "require_translations": true,
    "check_broken_links": true
  }
}
```

## 📊 Metadata System

### index.json

Tracks all documents in the system:

```json
{
  "documents": [
    {
      "id": "getting-started",
      "category": "guides",
      "versions": {
        "en": "1.0.0",
        "ko": "1.0.0"
      }
    }
  ],
  "statistics": {
    "total_documents": 1,
    "by_category": {
      "guides": 1
    }
  }
}
```

### links.json

Maps document relationships:

```json
{
  "links": {
    "getting-started": ["project-architecture"],
    "project-architecture": ["getting-started"]
  }
}
```

## 🎯 Categories

### architecture/

System design, architecture decisions, and structural documentation.

**Examples:**
- System architecture overview
- Component design
- Database schema
- API design patterns

### guides/

Step-by-step guides, tutorials, and how-to documentation.

**Examples:**
- Getting started guides
- Setup instructions
- Feature usage guides
- Best practices

### api/

API reference documentation and endpoint specifications.

**Examples:**
- REST API endpoints
- GraphQL schemas
- WebSocket events
- API authentication

## 🛠️ Maintenance

### Regular Tasks

1. **Update Dates**: Keep `updated` field current
2. **Check Links**: Verify all internal links work
3. **Sync Translations**: Ensure both languages are up-to-date
4. **Version Control**: Increment version numbers for significant changes

### Document Lifecycle

1. **Draft**: Initial creation
2. **Review**: Content verification
3. **Translation**: Korean version creation
4. **Published**: Both versions available
5. **Maintenance**: Regular updates and improvements

## 📚 Example Documents

Sample documents are available in:

- **English Guide**: `.claude/docs/en/guides/getting-started.md`
- **Korean Guide**: `.claude/docs/ko/guides/getting-started.md`
- **English Architecture**: `.claude/docs/en/architecture/project-architecture.md`
- **Korean Architecture**: `.claude/docs/ko/architecture/project-architecture.md`

## 🤝 Contributing

When contributing documentation:

1. Follow the established structure
2. Use the provided templates
3. Include proper frontmatter metadata
4. Provide both English and Korean versions
5. Update linked documents as needed
6. Test all internal links

## 📖 Additional Resources

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [Markdown Guide](https://www.markdownguide.org/)
- [YAML Frontmatter](https://jekyllrb.com/docs/front-matter/)

---

**Version:** 1.0.0
**Last Updated:** 2025-10-24
**Maintained by:** VibeEconomy Team
