# Guide Complet de Mise en Place du Formulaire de Contact

Ce guide détaille toutes les étapes nécessaires pour mettre en place un formulaire de contact fonctionnel avec Google reCAPTCHA v3 et l'envoi d'emails via Gmail.
Une manière pour moi de me souvenir de comment on fait pour une future opportunité.

---

## 📋 Table des matières

1. [Configuration Google reCAPTCHA v3](#1-configuration-google-recaptcha-v3)
2. [Configuration Gmail pour l'envoi d'emails](#2-configuration-gmail-pour-lenvoi-demails)
3. [Installation des dépendances](#3-installation-des-dépendances)
4. [Configuration des variables d'environnement](#4-configuration-des-variables-denvironnement)
5. [Création de la route API](#5-création-de-la-route-api)
6. [Mise à jour du composant formulaire](#6-mise-à-jour-du-composant-formulaire)
7. [Test et déploiement](#7-test-et-déploiement)

---

## 1. Configuration Google reCAPTCHA v3

### Étape 1.1 : Accéder à la console Google reCAPTCHA

1. Allez sur : https://www.google.com/recaptcha/admin/create
2. Connectez-vous avec votre compte Google

### Étape 1.2 : Créer une nouvelle clé reCAPTCHA

1. **Label** : Entrez un nom pour identifier votre site (ex: "FullTrackDev Contact Form")
2. **Type de reCAPTCHA** : Sélectionnez **"reCAPTCHA v3"**
3. **Domaines** : Ajoutez vos domaines autorisés :
   - Pour le développement local : `localhost`
   - Pour la production : `fulltrackdev.com` (ou votre domaine)
   - Ajoutez un domaine par ligne
4. **Propriétaires** : Votre email sera automatiquement ajouté
5. **Accepter les conditions de service** : Cochez la case
6. Cliquez sur **"Envoyer"**

### Étape 1.3 : Récupérer les clés

Après la création, vous obtiendrez deux clés :

- **Clé de site (Site Key)** : À utiliser côté client (frontend)
- **Clé secrète (Secret Key)** : À utiliser côté serveur (backend)

> ⚠️ **Important** : Conservez ces clés en sécurité. Ne commitez jamais la clé secrète dans votre dépôt Git.

---

## 2. Configuration Gmail pour l'envoi d'emails

### Étape 2.1 : Activer l'authentification à deux facteurs (2FA)

1. Allez sur : https://myaccount.google.com/security
2. Cherchez **"Validation en deux étapes"**
3. Cliquez sur **"Activer"** et suivez les instructions
4. Configurez votre méthode de validation (SMS, application, etc.)

### Étape 2.2 : Créer un mot de passe d'application

1. Une fois la 2FA activée, retournez sur : https://myaccount.google.com/security
2. Cherchez **"Mots de passe d'application"** (App Passwords)
3. Si vous ne voyez pas cette option, recherchez dans la barre de recherche : "app passwords"
4. Ou allez directement sur : https://myaccount.google.com/apppasswords
5. Cliquez sur **"Sélectionner une application"** → Choisissez **"Autre (nom personnalisé)"**
6. Entrez un nom : **"FullTrackDev Contact Form"**
7. Cliquez sur **"Générer"**
8. Google affichera un mot de passe de 16 caractères (format : xxxx xxxx xxxx xxxx)
9. **Copiez ce mot de passe immédiatement** (vous ne pourrez plus le voir après)

> ⚠️ **Important** : Ce mot de passe d'application remplacera votre mot de passe Gmail habituel pour l'envoi d'emails depuis votre application.

### Étape 2.3 : Informations à noter

Vous aurez besoin de :

- **Adresse email Gmail** : votre adresse complète (ex: `your-mail@gmail.com`)
- **Mot de passe d'application** : les 16 caractères générés (sans espaces)
- **Serveur SMTP Gmail** : `smtp.gmail.com`
- **Port SMTP** : `587` (TLS) ou `465` (SSL)

---

## 3. Installation des dépendances

### Étape 3.1 : Installer les packages npm nécessaires

Ouvrez votre terminal à la racine du projet et exécutez :

```bash
npm install nodemailer @types/nodemailer
```

**Explication des packages :**

- `nodemailer` : Bibliothèque pour envoyer des emails depuis Node.js
- `@types/nodemailer` : Types TypeScript pour nodemailer (déjà installé dans votre projet)

---

## 4. Configuration des variables d'environnement

### Étape 4.1 : Créer le fichier `.env.local`

À la racine de votre projet, créez un fichier `.env.local` :

```bash
touch .env.local
```

### Étape 4.2 : Ajouter les variables d'environnement

Ouvrez `.env.local` et ajoutez :

```env
# Google reCAPTCHA v3
NEXT_PUBLIC_RECAPTCHA_SITE_KEY=votre_site_key_recaptcha_ici
RECAPTCHA_SECRET_KEY=votre_secret_key_recaptcha_ici

# Gmail SMTP Configuration
GMAIL_USER=votre.email@gmail.com
GMAIL_APP_PASSWORD=votre_mot_de_passe_application_16_caracteres
EMAIL_TO=votre.email@gmail.com
```

**Remplacez les valeurs** :

- `votre_site_key_recaptcha_ici` : Votre clé de site reCAPTCHA
- `votre_secret_key_recaptcha_ici` : Votre clé secrète reCAPTCHA
- `votre.email@gmail.com` : Votre adresse Gmail
- `votre_mot_de_passe_application_16_caracteres` : Le mot de passe d'application (sans espaces)

> ⚠️ **Important** : Vérifiez que `.env.local` est bien dans votre `.gitignore`

### Étape 4.3 : Vérifier le .gitignore

Assurez-vous que votre fichier `.gitignore` contient :

```gitignore
.env*.local
.env
```

---

## 5. Création de la route API

### Étape 5.1 : Créer le fichier de route API

Créez le fichier : `app/api/contact/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import nodemailer from 'nodemailer';

interface ContactFormData {
  name: string;
  email: string;
  topic: string;
  subject: string;
  description: string;
  recaptchaToken: string;
}

export async function POST(request: NextRequest) {
  try {
    // 1. Récupérer les données du formulaire
    const body: ContactFormData = await request.json();
    const { name, email, topic, subject, description, recaptchaToken } = body;

    // 2. Validation des champs requis
    if (!name || !email || !topic || !subject || !description) {
      return NextResponse.json(
        { error: 'Tous les champs sont requis' },
        { status: 400 }
      );
    }

    if (!recaptchaToken) {
      return NextResponse.json(
        { error: 'Token reCAPTCHA manquant' },
        { status: 400 }
      );
    }

    // 3. Vérifier le token reCAPTCHA avec Google
    const recaptchaResponse = await fetch(
      'https://www.google.com/recaptcha/api/siteverify',
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/x-www-form-urlencoded',
        },
        body: `secret=${process.env.RECAPTCHA_SECRET_KEY}&response=${recaptchaToken}`,
      }
    );

    const recaptchaData = await recaptchaResponse.json();

    // 4. Vérifier le score reCAPTCHA (v3 renvoie un score entre 0.0 et 1.0)
    if (!recaptchaData.success || recaptchaData.score < 0.5) {
      console.error('reCAPTCHA verification failed:', recaptchaData);
      return NextResponse.json(
        {
          error: 'Vérification reCAPTCHA échouée. Veuillez réessayer.',
          score: recaptchaData.score,
        },
        { status: 400 }
      );
    }

    // 5. Configurer le transporteur Nodemailer avec Gmail
    const transporter = nodemailer.createTransport({
      host: 'smtp.gmail.com',
      port: 587,
      secure: false, // true pour le port 465, false pour les autres ports
      auth: {
        user: process.env.GMAIL_USER,
        pass: process.env.GMAIL_APP_PASSWORD,
      },
    });

    // 6. Configurer le contenu de l'email
    const mailOptions = {
      from: `"${name}" <${process.env.GMAIL_USER}>`, // Expéditeur (votre Gmail)
      to: process.env.EMAIL_TO, // Destinataire (votre email)
      replyTo: email, // L'email du visiteur pour pouvoir répondre directement
      subject: `[Contact Form] ${topic} - ${subject}`,
      html: `
        <!DOCTYPE html>
        <html>
          <head>
            <meta charset="utf-8">
            <style>
              body {
                font-family: Arial, sans-serif;
                line-height: 1.6;
                color: #333;
              }
              .container {
                max-width: 600px;
                margin: 0 auto;
                padding: 20px;
                background-color: #f4f4f4;
              }
              .content {
                background-color: white;
                padding: 30px;
                border-radius: 5px;
              }
              .header {
                background: linear-gradient(to right, #4f46e5, #6366f1);
                color: white;
                padding: 20px;
                border-radius: 5px 5px 0 0;
                margin: -30px -30px 20px -30px;
              }
              .field {
                margin-bottom: 15px;
              }
              .label {
                font-weight: bold;
                color: #4f46e5;
              }
              .value {
                margin-top: 5px;
                padding: 10px;
                background-color: #f9fafb;
                border-left: 3px solid #4f46e5;
              }
              .footer {
                margin-top: 30px;
                padding-top: 20px;
                border-top: 1px solid #e5e7eb;
                font-size: 12px;
                color: #6b7280;
                text-align: center;
              }
            </style>
          </head>
          <body>
            <div class="container">
              <div class="content">
                <div class="header">
                  <h2 style="margin: 0;">Nouveau message depuis le formulaire de contact</h2>
                </div>

                <div class="field">
                  <div class="label">Nom :</div>
                  <div class="value">${name}</div>
                </div>

                <div class="field">
                  <div class="label">Email :</div>
                  <div class="value"><a href="mailto:${email}">${email}</a></div>
                </div>

                <div class="field">
                  <div class="label">Sujet :</div>
                  <div class="value">${topic}</div>
                </div>

                <div class="field">
                  <div class="label">Objet :</div>
                  <div class="value">${subject}</div>
                </div>

                <div class="field">
                  <div class="label">Message :</div>
                  <div class="value">${description.replace(/\n/g, '<br>')}</div>
                </div>

                <div class="footer">
                  <p>Ce message a été envoyé depuis le formulaire de contact de FullTrackDev</p>
                  <p>Score reCAPTCHA : ${recaptchaData.score.toFixed(2)}/1.0</p>
                </div>
              </div>
            </div>
          </body>
        </html>
      `,
      text: `
        Nouveau message depuis le formulaire de contact

        Nom: ${name}
        Email: ${email}
        Sujet: ${topic}
        Objet: ${subject}

        Message:
        ${description}

        ---
        Score reCAPTCHA : ${recaptchaData.score}
      `,
    };

    // 7. Envoyer l'email
    await transporter.sendMail(mailOptions);

    // 8. Retourner une réponse de succès
    return NextResponse.json(
      {
        message: 'Email envoyé avec succès',
        recaptchaScore: recaptchaData.score,
      },
      { status: 200 }
    );
  } catch (error) {
    console.error("Erreur lors de l'envoi de l'email:", error);
    return NextResponse.json(
      {
        error: "Une erreur est survenue lors de l'envoi du message",
        details: error instanceof Error ? error.message : 'Unknown error',
      },
      { status: 500 }
    );
  }
}
```

---

## 6. Mise à jour du composant formulaire

### Étape 6.1 : Convertir le composant en Client Component

Remplacez le contenu de `app/[locale]/(default)/contact/page.tsx` par :

```typescript
'use client';

import { useState, FormEvent } from 'react';
import { useGoogleReCaptcha } from 'react-google-recaptcha-v3';
import PageIllustration from '@/components/page-illustration';
import FooterSeparator from '@/components/footer-separator';
import ReCaptchaProvider from '@/components/recaptcha-provider';

function ContactForm() {
  const { executeRecaptcha } = useGoogleReCaptcha();
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    topic: 'default',
    subject: '',
    description: '',
  });
  const [isLoading, setIsLoading] = useState(false);
  const [message, setMessage] = useState<{
    type: 'success' | 'error' | null;
    text: string;
  }>({ type: null, text: '' });

  const handleChange = (
    e: React.ChangeEvent<
      HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement
    >
  ) => {
    const { id, value } = e.target;
    setFormData((prev) => ({ ...prev, [id]: value }));
  };

  const handleSubmit = async (e: FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    setIsLoading(true);
    setMessage({ type: null, text: '' });

    try {
      // Validation des champs
      if (
        !formData.name ||
        !formData.email ||
        formData.topic === 'default' ||
        !formData.subject ||
        !formData.description
      ) {
        setMessage({
          type: 'error',
          text: 'Veuillez remplir tous les champs.',
        });
        setIsLoading(false);
        return;
      }

      // Exécuter reCAPTCHA v3
      if (!executeRecaptcha) {
        setMessage({
          type: 'error',
          text: 'reCAPTCHA not ready. Please try again.',
        });
        setIsLoading(false);
        return;
      }

      const recaptchaToken = await executeRecaptcha('contact_form');

      // Envoyer les données au backend
      const response = await fetch('/api/contact', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          ...formData,
          recaptchaToken,
        }),
      });

      const data = await response.json();

      if (response.ok) {
        setMessage({
          type: 'success',
          text: 'Message envoyé avec succès ! Je vous répondrai bientôt.',
        });
        // Réinitialiser le formulaire
        setFormData({
          name: '',
          email: '',
          topic: 'default',
          subject: '',
          description: '',
        });
      } else {
        setMessage({
          type: 'error',
          text: data.error || 'Une erreur est survenue. Veuillez réessayer.',
        });
      }
    } catch (error) {
      console.error('Error submitting form:', error);
      setMessage({
        type: 'error',
        text: 'Une erreur est survenue. Veuillez réessayer.',
      });
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <>
      <PageIllustration multiple />
      <section>
        <div className="mx-auto max-w-6xl px-4 sm:px-6">
          <div className="py-12 md:py-20">
            {/* Section header */}
            <div className="pb-12 text-center">
              <h1 className="animate-title pb-5 font-nacelle text-4xl font-semibold text-transparent md:text-5xl">
                Contact Me
              </h1>
              <div className="mx-auto max-w-3xl">
                <p className="text-xl text-indigo-200/65">
                  Whether you have an idea brewing, need business guidance, want
                  to kick off a build, or request an audit,
                </p>
                <p className="text-xl text-indigo-200/65">
                  or even want to talk about a racing seat (a dream never
                  hurts).
                </p>
                <p className="text-xl text-indigo-200/65">
                  {' '}
                  I would be happy to hear from you.
                </p>
              </div>
            </div>

            {/* Contact form */}
            <form className="mx-auto max-w-[640px]" onSubmit={handleSubmit}>
              <div className="space-y-5">
                {/* Message de feedback */}
                {message.type && (
                  <div
                    className={`rounded-lg p-4 ${
                      message.type === 'success'
                        ? 'bg-green-500/10 text-green-400 border border-green-500/20'
                        : 'bg-red-500/10 text-red-400 border border-red-500/20'
                    }`}
                  >
                    {message.text}
                  </div>
                )}

                <div className="flex flex-col gap-x-6 gap-y-4 md:flex-row">
                  <div className="flex-1">
                    <label
                      className="mb-1 block text-sm font-medium text-indigo-200/65"
                      htmlFor="name"
                    >
                      Name
                    </label>
                    <input
                      id="name"
                      type="text"
                      className="form-input w-full"
                      placeholder="Your name"
                      value={formData.name}
                      onChange={handleChange}
                      required
                    />
                  </div>
                </div>
                <div className="flex flex-col gap-x-6 gap-y-4 md:flex-row">
                  <div className="flex-1">
                    <label
                      className="mb-1 block text-sm font-medium text-indigo-200/65"
                      htmlFor="email"
                    >
                      Email
                    </label>
                    <input
                      id="email"
                      type="email"
                      className="form-input w-full"
                      placeholder="Enter your email address"
                      value={formData.email}
                      onChange={handleChange}
                      required
                    />
                  </div>
                </div>
                <div className="flex flex-col gap-x-6 gap-y-4 md:flex-row">
                  <div className="flex-1">
                    <label
                      className="mb-1 block text-sm font-medium text-indigo-200/65"
                      htmlFor="topic"
                    >
                      Topic
                    </label>
                    <select
                      id="topic"
                      className="form-select w-full text-gray-200"
                      value={formData.topic}
                      onChange={handleChange}
                      required
                    >
                      <option value={'default'} disabled>
                        Select a topic
                      </option>
                      <option value="Feedback on an article">
                        Feedback on an article
                      </option>
                      <option value="Web development project">
                        Web development project
                      </option>
                      <option value="Remote management advice">
                        Remote management advice
                      </option>
                      <option value="Racing">Racing</option>
                      <option value="Other">Other</option>
                    </select>
                  </div>
                  <div className="flex-1">
                    <label
                      className="mb-1 block text-sm font-medium text-indigo-200/65"
                      htmlFor="subject"
                    >
                      Subject
                    </label>
                    <input
                      id="subject"
                      type="text"
                      className="form-input w-full"
                      placeholder="Let us know how we can help"
                      value={formData.subject}
                      onChange={handleChange}
                      required
                    />
                  </div>
                </div>
                <div>
                  <label
                    className="mb-1 block text-sm font-medium text-indigo-200/65"
                    htmlFor="description"
                  >
                    Full description
                  </label>
                  <div className="relative">
                    <textarea
                      id="description"
                      rows={5}
                      className="form-textarea peer w-full text-gray-200 placeholder:text-transparent"
                      placeholder="Share as many details as you can."
                      value={formData.description}
                      onChange={handleChange}
                      required
                    />
                    <span
                      aria-hidden="true"
                      className="pointer-events-none absolute left-3 top-3 text-sm text-indigo-200/65 opacity-50 transition-opacity duration-150 peer-focus:opacity-0 peer-[&:not(:placeholder-shown)]:opacity-0"
                    >
                      Share as many details as you can.
                    </span>
                  </div>
                </div>
              </div>
              <div className="mt-8 flex w-full flex-col justify-between gap-5 md:flex-row md:items-center">
                <div className="w-full">
                  <button
                    type="submit"
                    disabled={isLoading}
                    className="btn group w-full bg-linear-to-t from-indigo-600 to-indigo-500 bg-[length:100%_100%] bg-[bottom] text-white shadow-[inset_0px_1px_0px_0px_--theme(--color-white/.16)] hover:bg-[length:100%_150%] disabled:opacity-50 disabled:cursor-not-allowed"
                  >
                    <span className="relative inline-flex items-center">
                      {isLoading ? 'Envoi en cours...' : 'Send'}
                      {!isLoading && (
                        <span className="ml-1 tracking-normal text-white/50 transition-transform group-hover:translate-x-0.5">
                          -&gt;
                        </span>
                      )}
                    </span>
                  </button>
                </div>
              </div>
              <div className="mt-4 text-center text-xs text-indigo-200/50">
                This site is protected by reCAPTCHA and the Google{' '}
                <a
                  href="https://policies.google.com/privacy"
                  target="_blank"
                  rel="noopener noreferrer"
                  className="underline hover:no-underline"
                >
                  Privacy Policy
                </a>{' '}
                and{' '}
                <a
                  href="https://policies.google.com/terms"
                  target="_blank"
                  rel="noopener noreferrer"
                  className="underline hover:no-underline"
                >
                  Terms of Service
                </a>{' '}
                apply.
              </div>
            </form>
          </div>
        </div>
      </section>
      <FooterSeparator />
    </>
  );
}

// Wrapper avec le Provider reCAPTCHA
export default function Contact() {
  return (
    <ReCaptchaProvider>
      <ContactForm />
    </ReCaptchaProvider>
  );
}
```

### Étape 6.2 : Installer le package reCAPTCHA pour React

```bash
npm install react-google-recaptcha-v3
```

### Étape 6.3 : Créer un Provider reCAPTCHA

Créez le fichier : `components/recaptcha-provider.tsx`

```typescript
'use client';

import { GoogleReCaptchaProvider } from 'react-google-recaptcha-v3';
import { ReactNode } from 'react';

interface ReCaptchaProviderProps {
  children: ReactNode;
}

export default function ReCaptchaProvider({
  children,
}: ReCaptchaProviderProps) {
  const recaptchaKey = process.env.NEXT_PUBLIC_RECAPTCHA_SITE_KEY;

  if (!recaptchaKey) {
    console.error('reCAPTCHA site key is not defined');
    return <>{children}</>;
  }

  return (
    <GoogleReCaptchaProvider
      reCaptchaKey={recaptchaKey}
      scriptProps={{
        async: true,
        defer: true,
        appendTo: 'head',
      }}
    >
      {children}
    </GoogleReCaptchaProvider>
  );
}
```

### Étape 6.4 : Comparaison des approches d'intégration

#### ❌ Approche NON recommandée : Provider dans le layout global

```typescript
// app/[locale]/(default)/layout.tsx
export default function DefaultLayout({ children }) {
  return (
    <ReCaptchaProvider>  {/* ❌ Chargé sur TOUTES les pages */}
      <main>{children}</main>
    </ReCaptchaProvider>
  );
}
```

**Inconvénients** :

- ❌ Script reCAPTCHA chargé sur toutes les pages (/, /about, /blog, etc.)
- ❌ ~50-100 KB de JavaScript supplémentaire partout
- ❌ Requêtes vers Google sur chaque page
- ❌ Impact négatif sur le score Lighthouse
- ❌ Temps de chargement plus lent pour toutes les pages

#### ✅ Approche RECOMMANDÉE : Provider isolé dans la page de contact

```typescript
// app/[locale]/(default)/contact/page.tsx
export default function Contact() {
  return (
    <ReCaptchaProvider>  {/* ✅ Chargé UNIQUEMENT sur /contact */}
      <ContactForm />
    </ReCaptchaProvider>
  );
}
```

**Avantages** :

- ✅ Le script reCAPTCHA (environ 50-100 KB) n'est chargé que sur la page de contact
- ✅ Meilleure performance globale du site (moins de JavaScript sur les autres pages)
- ✅ Lighthouse score amélioré pour les pages qui n'utilisent pas reCAPTCHA
- ✅ Moins de requêtes réseau inutiles
- ✅ Temps de chargement initial plus rapide pour la majorité des pages
- ✅ Principe de "Code Splitting" respecté

**Structure du composant** :

```
app/[locale]/(default)/contact/page.tsx
│
├─ Contact() [export default]
│   └─ <ReCaptchaProvider>
│       └─ <ContactForm />
│           ├─ useGoogleReCaptcha() ✓
│           └─ Formulaire avec tous les champs
│
└─ Script reCAPTCHA chargé UNIQUEMENT sur /contact

Autres pages (/, /about, /blog, etc.)
└─ Script reCAPTCHA NON chargé ✓ (Performance optimisée)
```

Cette architecture permet d'isoler les dépendances reCAPTCHA uniquement là où elles sont nécessaires.

> ℹ️ **Note importante** : Vous n'avez **PAS besoin** de modifier `app/[locale]/(default)/layout.tsx`. Le provider reCAPTCHA est déjà intégré directement dans la page de contact, ce qui est l'approche optimale.

---

## 7. Test et déploiement

### Étape 7.1 : Test en local

1. **Démarrer le serveur de développement** :

   ```bash
   npm run dev
   ```

2. **Vérifier que reCAPTCHA est chargé uniquement sur la page de contact** :
   - Ouvrez votre navigateur sur `http://localhost:3000`
   - Ouvrez les DevTools (F12) → Onglet "Network"
   - Rechargez la page d'accueil
   - ✅ Vous ne devriez **PAS** voir de requêtes vers `google.com/recaptcha`
   - Naviguez vers `http://localhost:3000/contact`
   - ✅ Maintenant vous devriez voir les requêtes reCAPTCHA apparaître
   - Ceci confirme que le script est chargé uniquement sur la page de contact !

3. **Accéder au formulaire** :
   - Ouvrez votre navigateur sur `http://localhost:3000/contact`

4. **Tester le formulaire** :
   - Remplissez tous les champs
   - Cliquez sur "Send"
   - Vérifiez votre boîte Gmail pour voir l'email reçu

5. **Vérifier la console** :
   - Console navigateur : Pour les erreurs côté client
   - Terminal : Pour les logs côté serveur

### Étape 7.2 : Déboguer les problèmes courants

#### Problème 1 : "Token reCAPTCHA manquant"

- Vérifiez que `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` est bien définie dans `.env.local`
- Assurez-vous que le provider est bien installé dans votre layout

#### Problème 2 : "Vérification reCAPTCHA échouée"

- Vérifiez que votre domaine est bien ajouté dans la console Google reCAPTCHA
- Pour le développement local, assurez-vous d'avoir ajouté `localhost`

#### Problème 3 : Erreur d'envoi d'email

- Vérifiez que votre mot de passe d'application est correct (16 caractères sans espaces)
- Vérifiez que la 2FA est activée sur votre compte Gmail
- Testez avec un compte Gmail différent si nécessaire

#### Problème 4 : CORS ou variables d'environnement

- Redémarrez votre serveur après avoir modifié `.env.local`
- Vérifiez que les variables commençant par `NEXT_PUBLIC_` sont accessibles côté client

### Étape 7.3 : Test de sécurité reCAPTCHA

1. Dans la console Google reCAPTCHA (https://www.google.com/recaptcha/admin), vous pouvez :
   - Voir les statistiques d'utilisation
   - Analyser les scores reCAPTCHA
   - Ajuster le seuil de score dans votre code (actuellement 0.5)

2. **Scores reCAPTCHA** :
   - 1.0 : Très probablement un humain
   - 0.5 : Score neutre (seuil recommandé)
   - 0.0 : Très probablement un bot

### Étape 7.4 : Déploiement en production

#### Sur Vercel (recommandé pour Next.js) :

1. **Ajouter les variables d'environnement** :
   - Allez dans votre projet Vercel
   - Settings → Environment Variables
   - Ajoutez toutes les variables de votre `.env.local`

2. **Mettre à jour les domaines reCAPTCHA** :
   - Retournez sur https://www.google.com/recaptcha/admin
   - Cliquez sur votre clé reCAPTCHA
   - Ajoutez votre domaine de production (ex: `fulltrackdev.com`)

3. **Déployer** :

   ```bash
   git add .
   git commit -m "feat: add working contact form with reCAPTCHA v3 and Gmail"
   git push
   ```

4. **Tester en production** :
   - Visitez votre site en production
   - Testez le formulaire de contact
   - Vérifiez la réception de l'email

#### Sur d'autres plateformes :

Assurez-vous de :

- Définir toutes les variables d'environnement
- Ajouter le domaine dans la console reCAPTCHA
- Permettre les connexions sortantes vers Gmail (port 587)

---

## 📊 Récapitulatif des fichiers modifiés/créés

### Fichiers créés :

1. `.env.local` - Variables d'environnement
2. `app/api/contact/route.ts` - Route API pour traiter le formulaire
3. `components/recaptcha-provider.tsx` - Provider reCAPTCHA

### Fichiers modifiés :

1. `app/[locale]/(default)/contact/page.tsx` - Formulaire avec logique client et provider reCAPTCHA intégré
2. `package.json` - Dépendances ajoutées

### Fichiers NON modifiés :

- ❌ `app/[locale]/(default)/layout.tsx` - **Pas besoin de toucher au layout !** Le provider est isolé uniquement dans la page de contact pour de meilleures performances.

---

## 🔐 Sécurité et bonnes pratiques

### ✅ Ce qui est déjà sécurisé :

- reCAPTCHA v3 pour empêcher les bots
- Validation côté serveur et client
- Variables d'environnement pour les secrets
- Mot de passe d'application Gmail (pas le mot de passe principal)
- Protection CSRF via Next.js

### ⚠️ Recommandations supplémentaires :

1. **Rate Limiting** : Considérez l'ajout d'un limiteur de requêtes pour éviter l'abus
2. **Sanitization** : Les entrées sont déjà protégées par React, mais restez vigilant
3. **Logs** : Gardez des logs pour surveiller les tentatives suspectes
4. **Backup** : Considérez l'envoi à plusieurs adresses ou l'utilisation d'un service de backup

---

## 🎯 Checklist finale avant le déploiement

- [ ] reCAPTCHA v3 configuré avec les bonnes clés
- [ ] Mot de passe d'application Gmail créé et testé
- [ ] Variables d'environnement définies dans `.env.local`
- [ ] `.env.local` dans `.gitignore`
- [ ] Dépendances installées (`nodemailer`, `react-google-recaptcha-v3`)
- [ ] Route API créée et testée
- [ ] Composant formulaire mis à jour
- [ ] Provider reCAPTCHA intégré dans le layout
- [ ] Test local réussi avec réception d'email
- [ ] Domaines ajoutés dans la console reCAPTCHA
- [ ] Variables d'environnement définies sur la plateforme de déploiement
- [ ] Test en production réussi



