# weightcutai-core
AI-powered weight management platform for combat sport athletes
WeightCutAI

AI-powered weight management platform for combat sport athletes

WeightCutAI replaces dangerous weight-cutting practices in wrestling and combat sports with a precision physiology-based approach. Built by a varsity wrestler who lived the problem firsthand.

---

## The Problem

Rapid weight cutting — crash dieting, extreme dehydration, saunas — is a normalized and dangerous practice in wrestling and combat sports. It hospitalizes athletes every year and compromises performance, long-term health, and in rare cases, costs lives. The information needed to do this safely already exists in sports science. It just wasn't accessible to high school athletes.

## What WeightCutAI Does

WeightCutAI models an athlete's weight as a multi-compartment dynamical system — tracking water, glycogen, and fat independently — and generates a personalized, health-first cut plan that gets athletes to their target weight class without compromising their body or their performance.

- **Personalized cut planning** — generates an 8-week protocol based on the athlete's current weight, target weight class, competition date, and metabolic profile
- **Real-time compliance tracking** — daily check-ins surface deviations early so the plan adjusts before they compound
- **Coach dashboard** — team-level visibility so coaches can monitor athletes without invasive daily check-ins
- **Education layer** — every recommendation is explained in plain language so athletes understand the why, not just the what

## Technical Overview

The core optimization engine is built in Python and models weight as a constrained dynamical system with three compartments:

```
W_total(t) = W_water(t) + W_glycogen(t) + W_fat(t)
```

Each compartment responds differently to training load, nutrition, and time — and the engine generates a cut plan that respects physiological bounds at every step.

**Stack:**
- Core engine: Python (NumPy, SciPy)
- Backend: Supabase (PostgreSQL + Row Level Security)
- Frontend: Next.js 14, TypeScript, Tailwind CSS
- Hosting: Vercel

## Research Foundation

The methodology underlying WeightCutAI is described in:

> *"Modeling Rapid Weight Loss as a Constrained Optimization Problem"*  
> Shaan Kahlon, 2025 — arXiv preprint (cs.LG)

An IRB-approved clinical study (n=96) examining how real-time biofeedback affects weight management compliance in adolescent athletes is currently in preparation for submission to ACM CHI 2026, in collaboration with the Paul G. Allen School at the University of Washington.

## Traction

- 3,800+ active athlete accounts across 29 states
- 71% 30-day retention
- $6,200 MRR
- 501(c)(3) nonprofit arm serving underserved school programs at no cost

## Status

The core platform is proprietary and closed-source. This repository serves as a public reference for the project's methodology, architecture, and research foundation.

For collaboration, research inquiries, or partnership opportunities:  
📧 shaankahlon@gmail.com  
🌐 [weightcutai.base44.app](https://weightcutai.base44.app)

---

*Founded 2023. Bellevue, WA.*
