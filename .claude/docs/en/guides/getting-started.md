---
id: getting-started
title:
  en: "Getting Started with VibeEconomy"
  ko: "VibeEconomy 시작하기"
category: guides
tags: [getting-started, setup, beginner]
version: 1.0.0
created: 2025-10-24
updated: 2025-10-24
linked_docs: [project-architecture]
translations:
  en: docs/en/guides/getting-started.md
  ko: docs/ko/guides/getting-started.md
---

# Getting Started with VibeEconomy

## Overview

Welcome to VibeEconomy! This guide will help you get started with the project, from initial setup to running your first instance.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Project](#running-the-project)
- [Next Steps](#next-steps)

## Prerequisites

Before you begin, ensure you have the following installed:

- Node.js (v18 or higher)
- npm or yarn
- Git

## Installation

1. Clone the repository:

```bash
git clone https://github.com/ParkHaro/VibeEconomy.git
cd VibeEconomy
```

2. Install dependencies:

```bash
npm install
# or
yarn install
```

## Configuration

Create a `.env` file in the root directory:

```env
# Add your configuration here
NODE_ENV=development
PORT=3000
```

## Running the Project

Start the development server:

```bash
npm run dev
# or
yarn dev
```

The application will be available at `http://localhost:3000`.

## Next Steps

- Read the [Project Architecture](../architecture/project-architecture.md) documentation
- Explore the API reference
- Join our community discussions

## Troubleshooting

If you encounter any issues:

1. Ensure all prerequisites are installed
2. Check that you're using the correct Node.js version
3. Clear node_modules and reinstall: `rm -rf node_modules && npm install`

## Getting Help

- Check the documentation in `.claude/docs`
- Open an issue on GitHub
- Contact the development team

---

**Last Updated:** 2025-10-24
**Version:** 1.0.0
