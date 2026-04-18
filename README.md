# PSLP — Frontend (React + Vite)Plateforme de Suivi Longitudinal du Patient — Interface utilisateur développée avec **React 18**, **Vite**, **React Router v6** et **i18next** (fr/en).
---## Table des matières1. [Description](#description)
2. [Prérequis](#prérequis)
3. [Installation & démarrage](#installation--démarrage)
4. [Variables d'environnement](#variables-denvironnement)
5. [Structure des sources](#structure-des-sources)
6. [Interfaces (pages)](#interfaces-pages)   - [LoginPage — `/login`](#loginpage--login)   - [DashboardPage — `/`](#dashboardpage--)   - [PatientsPage — `/patients`](#patientspage--patients)   - [PatientDetailPage — `/patients/:id`](#patientdetailpage--patientsid)   - [ReceptionPage — `/reception`](#receptionpage--reception)   - [NursePage — `/nurse`](#nursepage--nurse)   - [DoctorPage — `/doctor`](#doctorpage--doctor)   - [LabPage — `/lab`](#labpage--lab)   - [TransfersPage — `/transfers`](#transferspage--transfers)   - [AdminPage — `/admin`](#adminpage--admin)
7. [Composants partagés](#composants-partagés)
8. [Gestion hors-ligne (PWA)](#gestion-hors-ligne-pwa)
9. [Tests E2E (Playwright)](#tests-e2e-playwright)
10. [Commandes utiles](#commandes-utiles)
---
## DescriptionL'interface est une **Single Page Application (SPA)** qui communique avec le backend Laravel via l'API REST `/api/v1`. Elle supporte le mode **hors-ligne (PWA)** grâce à un Service Worker, une file d'actions locales (`IndexedDB` / `localStorage`) et une synchronisation automatique à la reconnexion.Les routes protégées vérifient le **rôle** de l'utilisateur connecté avant d'afficher la page correspondante.
---
## Prérequis
| Outil | Version minimale |
|---|---|
| Node.js | 18 |
p| npm | 9 |
---
## Installation & démarrage
```bash
# Depuis la racine du runllnpm
cd frontend_react
npm run dev
# Accessible sur http://localhost:5173
```
Build de production :
```bash
