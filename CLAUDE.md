# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SkyMatch is an AI-powered social astrology platform that combines personalized horoscope generation, compatibility matching, and social interaction features. The platform uses a Python monorepo architecture with microservices for scalability.

Core Features:
- Personalized daily AI-generated horoscopes using astrology calculations
- User compatibility matching based on astrological synastry
- Real-time social interaction and chat
- Technical astrology tools for power users
- Birth chart calculations using Swiss ephemeris

## Tech Stack

**Backend**: Python 3.12+, FastAPI, Pydantic, SQLAlchemy/SQLModel
**Databases**: PostgreSQL (primary), Redis (caching/pub-sub), MongoDB (later phases for AI content/social)
**Astrology**: pyswisseph (Swiss ephemeris), custom wrapper library
**Real-time**: WebSocket (FastAPI), Redis pub/sub, background workers
**AI**: Hosted LLM with prompt templates and caching

## Monorepo Structure

```
astro-platform/
├── apps/
│   ├── api-gateway/
│   ├── user-service/
│   ├── astrology-service/
│   ├── ai-content-service/
│   ├── matching-service/
│   ├── social-service/
│   └── notification-service/
├── libs/
│   ├── astrology-core/
│   ├── ai-prompts/
│   ├── auth/
│   ├── common/
│   └── events/
├── ml/
├── infra/
└── docs/
```

## Development Commands

*To be populated as services are implemented*

Typical Python development commands:
- Install dependencies: `pip install -r requirements.txt`
- Run tests: `pytest`
- Lint: `black` + `flake8` or `ruff`
- Type check: `mypy`
- Start services: Service-specific FastAPI commands

## Architecture Principles

**Microservices**: Each service handles specific domain logic (users, astrology, AI, matching, social)
**Event-driven**: Services communicate via events and pub/sub patterns
**Caching**: Heavy astrology calculations are cached, AI content is cached with versioning
**Lean ORM**: Minimal ORM usage, direct SQL when needed for performance
**AI Pipeline**: Astro Data → Feature Builder → Prompt Builder → LLM → Post-process → Cache

## Development Phases

1. **Foundation** (Weeks 1-4): Monorepo setup, user service, auth, database schemas
2. **Astrology Core** (Weeks 5-8): Swiss ephemeris integration, natal charts, transits
3. **AI Content** (Weeks 9-12): Prompt system, daily horoscope generation
4. **Matching Engine** (Weeks 13-16): Compatibility algorithms, candidate ranking
5. **Social & Chat** (Weeks 17-20): WebSocket infrastructure, real-time messaging
6. **Technical Tools** (Weeks 21-24): Chart visualization, aspect grids, performance optimization

## Key Implementation Notes

- Use pyswisseph for accurate astronomical calculations
- Build internal wrapper around Swiss ephemeris for easier API
- Cache expensive astrology calculations (natal charts, transits)
- Implement prompt versioning for AI content generation
- Rate limit LLM API calls and implement fallback templates
- Use WebSocket for real-time features with Redis pub/sub backend
- Start with PostgreSQL for all data storage in early phases
- Introduce MongoDB in later phases for AI content caching and social features
- Store structured user/profile data in PostgreSQL, flexible content in MongoDB (post-MVP)