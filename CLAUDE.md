# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
# Development
npm run dev                    # Start development server on port 3000
npm run build                  # Build for production
npm run build:prod             # Build with production optimizations
npm run preview                # Preview production build on port 4173
npm run type-check             # Run TypeScript type checking

# Docker
npm run docker:build           # Build Docker image
npm run docker:run             # Run container on port 8080
npm run docker:compose         # Start with docker-compose
npm run docker:compose:build   # Build and start with docker-compose
npm run docker:logs            # View container logs

# Maintenance
npm run clean                  # Remove dist, node_modules, package-lock.json
npm run install:clean          # Clean and reinstall dependencies
```

## Architecture Overview

This is an AI-powered business receptionist application built with Vue 3, TypeScript, and Tailwind CSS. The application uses a **single-business deployment model** where each instance serves one specific business.

### Key Architecture Patterns

**State Management (Pinia Stores):**
- `app.ts` - Application state, business config loading, and scraping initialization
- `chat.ts` - Chat functionality and message handling
- `content.ts` - Content management and display logic
- `knowledge.ts` - Knowledge base and website scraping functionality

**Business Configuration:**
- All business-specific data lives in `src/data/business.json`
- Single source of truth for branding, content, knowledge base, and scraping config
- Can be overridden by external API if `VITE_API_URL` is configured

**Content System:**
- Dynamic content panel that displays different content types based on chat context
- Content types: PDFs, videos, images, forms, booking widgets, websites
- Content suggestions driven by AI chat interactions

**Website Scraping:**
- Automated website content scraping using `businessScraper.ts`
- Scheduled updates via `contentScheduler.ts`
- Configurable selectors and update schedules in business config
- HACCP-compliant content indexing for knowledge base

**Widget Architecture:**
- `SimpleWidget.vue` - Embeddable chat widget for external websites
- `WidgetApp.vue` - Standalone widget application
- Cross-origin embedding support with microphone access

### Important Implementation Details

**Business Config Loading Pattern:**
1. Try external API first (if `VITE_API_URL` set)
2. Fallback to static `business.json`
3. Initialize knowledge store with business data
4. Start automated scraping if enabled

**Trader Integration:**
- Trader network data in `src/data/trader.json`
- Trader search and filtering via `traderService.ts`
- Specialized trader-related knowledge base entries and search results

**Voice Support:**
- Text-to-speech via `useVoice.ts` composable
- Voice enablement controlled by business settings
- Accessibility-focused implementation

## Development Guidelines

**Component Organization:**
- `components/chat/` - Chat interface components
- `components/content/` - Content display components (PDFs, videos, forms, etc.)
- `components/layout/` - Main layout components
- `components/widget/` - Embeddable widget components

**Service Layer:**
- Business logic in `services/` directory
- Scraping logic in `businessScraper.ts`
- Automated scheduling in `contentScheduler.ts`
- Trader operations in `traderService.ts`

**Type Safety:**
- All types defined in `src/types/index.ts`
- Strict TypeScript configuration
- Vue 3 Composition API with TypeScript

**Configuration Management:**
- Environment variables prefixed with `VITE_`
- Business config supports both static and API-driven modes
- Branding and content fully configurable per business

**Styling:**
- Tailwind CSS for all styling
- Business-specific colors from config applied via CSS variables
- Responsive design for desktop, tablet, and mobile

## Testing and Quality

- Run `npm run type-check` before committing changes
- Test widget embedding with cross-origin scenarios
- Verify scraping functionality with different website structures
- Test voice features across different browsers