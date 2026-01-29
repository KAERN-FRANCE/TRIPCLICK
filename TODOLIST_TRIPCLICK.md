# TODOLIST TRIPCLICK - MVP Complet

> **Equipe** : 4 personnes (2 Frontend/Mobile + 1 Backend + 1 Full-stack/DevOps)
> **Duree** : 4 semaines
> **Legende assignation** :
> - `[F1]` `[F2]` = Developpeurs Frontend/Mobile
> - `[B]` = Developpeur Backend
> - `[D]` = Full-stack/DevOps
> - `[ALL]` = Toute l'equipe

---

## PHASE 0 : PREPARATION (Avant Semaine 1)

### 0.1 Organisation Projet
- [ ] `[ALL]` Reunion de lancement - definition des roles et responsabilites
- [ ] `[D]` Creer le repository GitHub principal
- [ ] `[D]` Configurer GitHub Projects avec les colonnes (Backlog, To Do, In Progress, Review, Done)
- [ ] `[D]` Creer les labels GitHub (frontend, backend, api, bug, urgent, etc.)
- [ ] `[D]` Configurer les branches (main, develop, feature/*)
- [ ] `[D]` Rediger le fichier CONTRIBUTING.md (conventions de code, process PR)
- [ ] `[ALL]` Definir les conventions de nommage (commits, branches, composants)
- [ ] `[ALL]` Planifier les daily standups (horaire, format)
- [ ] `[ALL]` Planifier les reviews de fin de semaine

### 0.2 Comptes et Acces API (CRITIQUE)
- [ ] `[B]` Creer un compte Amadeus for Developers (vols) - https://developers.amadeus.com
- [ ] `[B]` Obtenir les cles API Amadeus (Self-Service, 500 appels/mois gratuits)
- [ ] `[B]` Creer un compte Booking.com Affiliate Partner (hotels) - demande d'affiliation
- [ ] `[B]` Alternative hotels : Creer compte Hotels.com Affiliate ou Hotelbeds
- [ ] `[B]` Creer un compte GetYourGuide Partner (activites) - https://partner.getyourguide.com
- [ ] `[B]` Alternative activites : Creer compte Viator Partner Program
- [ ] `[B]` Creer un compte Stripe (paiement) - https://stripe.com
- [ ] `[B]` Configurer Stripe en mode Test avec cles de test
- [ ] `[D]` Creer un compte Supabase (BDD + Auth) - https://supabase.com
- [ ] `[D]` Alternative BDD : Creer compte Firebase si Supabase insuffisant
- [ ] `[B]` Creer un compte Anthropic (Claude API) pour analyse IA - https://console.anthropic.com
- [ ] `[B]` Alternative IA : Creer compte OpenAI (GPT-4 Vision) en backup
- [ ] `[D]` Creer un compte Meta for Developers (Instagram API) - https://developers.facebook.com
- [ ] `[D]` Configurer une App Facebook/Instagram en mode developpement
- [ ] `[D]` Demander les permissions Instagram Basic Display API
- [ ] `[B]` Creer un compte SendGrid ou Resend (envoi emails) - gratuit
- [ ] `[ALL]` Documenter toutes les cles API dans un gestionnaire de secrets (1Password, Doppler)

### 0.3 Fallback Instagram (DECISION REQUISE)
- [ ] `[ALL]` Reunion decision : choisir la strategie fallback Instagram
- [ ] `[F1]` Si import manuel : concevoir l'interface d'upload d'images
- [ ] `[B]` Si donnees simulees : preparer un jeu de donnees de test (10-15 posts voyage)
- [ ] `[D]` Si les deux : prioriser import manuel + donnees demo en backup

### 0.4 Design et Maquettes
- [ ] `[F1]` Definir la charte graphique (couleurs, typographie, spacing)
- [ ] `[F1]` Creer le logo TripClick (ou placeholder temporaire)
- [ ] `[F1]` Maquetter les ecrans principaux sur Figma :
  - [ ] Ecran de bienvenue / Onboarding
  - [ ] Ecran inscription / connexion
  - [ ] Ecran connexion Instagram
  - [ ] Ecran analyse en cours (animation)
  - [ ] Ecran selection destination
  - [ ] Ecran configuration voyage (dates, depart, duree, voyageurs)
  - [ ] Ecran affichage 3 formules
  - [ ] Ecran detail formule
  - [ ] Ecran personnalisation (hotels, activites)
  - [ ] Ecran recapitulatif pre-paiement
  - [ ] Ecran paiement Stripe
  - [ ] Ecran confirmation
  - [ ] Ecran "Mes Voyages"
  - [ ] Ecran detail voyage + documents
- [ ] `[F2]` Reviewer et valider les maquettes
- [ ] `[ALL]` Validation finale des maquettes

---

## SEMAINE 1 : FONDATIONS

### 1.1 Setup Technique Mobile (React Native / Expo)
- [ ] `[D]` Initialiser le projet Expo : `npx create-expo-app tripclick`
- [ ] `[D]` Configurer TypeScript
- [ ] `[D]` Installer et configurer ESLint + Prettier
- [ ] `[D]` Configurer la structure de dossiers :
  ```
  /src
    /components (composants reutilisables)
    /screens (ecrans)
    /navigation (React Navigation)
    /services (API calls)
    /hooks (custom hooks)
    /store (state management)
    /utils (helpers)
    /constants (config, couleurs, etc.)
    /types (TypeScript types)
    /i18n (traductions)
  ```
- [ ] `[D]` Installer React Navigation (stack + bottom tabs)
- [ ] `[D]` Installer les dependances essentielles :
  - [ ] `expo-secure-store` (stockage tokens)
  - [ ] `expo-image-picker` (fallback upload images)
  - [ ] `expo-document-picker`
  - [ ] `expo-file-system`
  - [ ] `expo-linking`
  - [ ] `react-native-reanimated` (animations)
  - [ ] `@stripe/stripe-react-native`
- [ ] `[D]` Configurer les variables d'environnement (.env)
- [ ] `[D]` Setup du state management (Zustand recommande ou Context API)
- [ ] `[D]` Creer le fichier de configuration API (baseURL, headers)

### 1.2 Setup Backend (Next.js API Routes ou N8N)
- [ ] `[B]` Choisir entre Next.js API Routes ou N8N (recommande : Next.js pour controle)
- [ ] `[B]` Si Next.js : Initialiser le projet `npx create-next-app@latest tripclick-backend`
- [ ] `[B]` Configurer TypeScript backend
- [ ] `[B]` Structurer les API routes :
  ```
  /app/api
    /auth (inscription, connexion, refresh)
    /instagram (connexion, likes)
    /analyze (analyse IA)
    /search (vols, hotels, activites)
    /booking (reservation, paiement)
    /user (profil, voyages)
  ```
- [ ] `[B]` Installer les dependances backend :
  - [ ] `@supabase/supabase-js`
  - [ ] `stripe`
  - [ ] `@anthropic-ai/sdk` (ou `openai`)
  - [ ] `amadeus` (SDK officiel)
  - [ ] `resend` (ou `@sendgrid/mail`)
  - [ ] `zod` (validation)
- [ ] `[B]` Configurer les variables d'environnement backend
- [ ] `[B]` Creer les middlewares (auth, rate limiting, error handling)

### 1.3 Setup Base de Donnees (Supabase)
- [ ] `[D]` Creer le projet Supabase
- [ ] `[D]` Configurer l'authentification email/password
- [ ] `[D]` Designer et creer le schema de base de donnees :
  ```sql
  -- Table users (extension de auth.users)
  - id, email, full_name, preferred_language, created_at

  -- Table instagram_connections
  - id, user_id, instagram_user_id, access_token, token_expires_at, connected_at

  -- Table analyzed_likes
  - id, user_id, analysis_id, instagram_post_url, image_url, detected_destination, detected_hotel_type, detected_activities, confidence_score, analyzed_at

  -- Table trip_configurations
  - id, user_id, destination, departure_city, start_date, end_date, duration_days, travelers_count, created_at

  -- Table trip_proposals
  - id, configuration_id, formula_type (essentiel/confort/premium), flight_details, hotel_details, activities_details, total_price, currency, created_at

  -- Table bookings
  - id, user_id, proposal_id, status (pending/confirmed/cancelled), payment_intent_id, total_paid, booked_at, confirmation_sent_at

  -- Table booking_documents
  - id, booking_id, document_type (flight_ticket/hotel_voucher/activity_voucher), file_url, created_at
  ```
- [ ] `[D]` Configurer les Row Level Security (RLS) policies
- [ ] `[D]` Creer les indexes pour les requetes frequentes
- [ ] `[D]` Tester les connexions depuis le backend

### 1.4 Authentification - US-01 (Inscription/Connexion)
- [ ] `[F1]` Creer l'ecran de bienvenue (Welcome Screen)
- [ ] `[F1]` Creer l'ecran d'inscription :
  - [ ] Champs : email, mot de passe, confirmation mot de passe
  - [ ] Validation des champs (format email, force mot de passe)
  - [ ] Bouton "S'inscrire"
  - [ ] Lien vers connexion
- [ ] `[F1]` Creer l'ecran de connexion :
  - [ ] Champs : email, mot de passe
  - [ ] Bouton "Se connecter"
  - [ ] Lien "Mot de passe oublie"
  - [ ] Lien vers inscription
- [ ] `[F1]` Creer l'ecran de recuperation mot de passe
- [ ] `[B]` Implementer l'API POST /auth/register
- [ ] `[B]` Implementer l'API POST /auth/login
- [ ] `[B]` Implementer l'API POST /auth/logout
- [ ] `[B]` Implementer l'API POST /auth/forgot-password
- [ ] `[B]` Implementer l'API POST /auth/refresh-token
- [ ] `[F1]` Integrer les appels API dans les ecrans
- [ ] `[F1]` Gerer le stockage securise du token (expo-secure-store)
- [ ] `[F1]` Implementer la persistence de session (auto-login)
- [ ] `[F2]` Creer le composant de gestion d'erreurs (toasts/alerts)

### 1.5 Connexion Instagram - US-02, US-03
- [ ] `[D]` Configurer l'App Facebook/Instagram en mode developpement
- [ ] `[D]` Ajouter les URLs de redirection OAuth
- [ ] `[B]` Implementer le flow OAuth Instagram Basic Display API :
  - [ ] GET /instagram/auth-url (genere l'URL d'autorisation)
  - [ ] GET /instagram/callback (recoit le code, echange contre token)
  - [ ] POST /instagram/disconnect (revoque l'acces)
- [ ] `[B]` Stocker le token Instagram en base (chiffre)
- [ ] `[B]` Implementer le refresh du token Instagram (tokens expirent apres 60 jours)
- [ ] `[F2]` Creer l'ecran de connexion Instagram :
  - [ ] Explication de pourquoi connecter Instagram
  - [ ] Bouton "Connecter Instagram"
  - [ ] WebView ou Linking pour le flow OAuth
- [ ] `[F2]` Gerer le retour du callback OAuth dans l'app
- [ ] `[F2]` Afficher l'etat de connexion Instagram (connecte/non connecte)
- [ ] `[F2]` Bouton de deconnexion Instagram
- [ ] `[F2]` Gerer les erreurs OAuth (refus, expiration, etc.)

### 1.6 Fallback Instagram (si API bloquee)
- [ ] `[F2]` Creer l'ecran d'upload manuel d'images :
  - [ ] Bouton "Importer depuis la galerie"
  - [ ] Limite a 20 images max
  - [ ] Apercu des images selectionnees
  - [ ] Possibilite de supprimer une image
- [ ] `[B]` Implementer l'upload d'images vers Supabase Storage
- [ ] `[B]` API POST /images/upload (multipart/form-data)
- [ ] `[F2]` Creer le mode demo avec donnees pre-chargees :
  - [ ] Bouton "Essayer avec des exemples"
  - [ ] Charger un jeu de donnees test
- [ ] `[B]` Preparer le jeu de donnees de demo (JSON avec URLs images voyage)

### 1.7 Navigation et Structure App
- [ ] `[F2]` Configurer React Navigation :
  - [ ] Auth Stack (Welcome, Login, Register, ForgotPassword)
  - [ ] Main Stack (Home, InstagramConnect, Analysis, etc.)
  - [ ] Tab Navigator (Home, MyTrips, Profile)
- [ ] `[F2]` Implementer la logique de navigation conditionnelle (auth/non-auth)
- [ ] `[F2]` Creer le composant Header reutilisable
- [ ] `[F2]` Creer le composant BottomTabBar personnalise

### 1.8 Tests Semaine 1
- [ ] `[ALL]` Tester le flow complet inscription -> connexion -> deconnexion
- [ ] `[ALL]` Tester la connexion Instagram (ou fallback)
- [ ] `[ALL]` Verifier le stockage securise des tokens
- [ ] `[D]` Ecrire les premiers tests unitaires (auth services)
- [ ] `[ALL]` Review de code collective

---

## SEMAINE 2 : ANALYSE IA ET RECHERCHE

### 2.1 Recuperation des Likes Instagram - US-04
- [ ] `[B]` Implementer l'API GET /instagram/media (recupere les posts)
- [ ] `[B]` Filtrer pour ne garder que les 50 derniers likes
- [ ] `[B]` Extraire les donnees utiles : image_url, caption, timestamp
- [ ] `[B]` Gerer la pagination si necessaire
- [ ] `[B]` Stocker les likes recuperes en cache (Redis ou table temporaire)
- [ ] `[F1]` Creer l'ecran "Analyse en cours" avec animation
- [ ] `[F1]` Afficher une progress bar ou indicateur de chargement
- [ ] `[F1]` Messages d'etapes : "Recuperation de vos likes...", "Analyse en cours..."

### 2.2 Analyse IA des Images - US-05
- [ ] `[B]` Concevoir le prompt d'analyse pour Claude/GPT-4 Vision :
  - [ ] Detection de destination (ville, pays, region)
  - [ ] Detection de type d'hebergement (hotel luxe, boutique, auberge, etc.)
  - [ ] Detection d'activites (plage, randonnee, culture, gastronomie, etc.)
  - [ ] Score de confiance pour chaque detection
- [ ] `[B]` Implementer le service d'analyse IA :
  - [ ] Fonction analyzeImage(imageUrl) -> AnalysisResult
  - [ ] Gestion des erreurs et retries
  - [ ] Rate limiting (eviter de depasser les quotas API)
- [ ] `[B]` Implementer l'API POST /analyze/likes :
  - [ ] Prend la liste des likes en entree
  - [ ] Analyse chaque image (ou batch)
  - [ ] Aggrege les resultats
  - [ ] Retourne les destinations detectees avec scores
- [ ] `[B]` Stocker les resultats d'analyse en base
- [ ] `[B]` Optimiser : analyser en parallele (batch de 5-10 images)
- [ ] `[B]` Gerer le timeout et les images non analysables

### 2.3 Selection de Destination - US-06
- [ ] `[F1]` Creer l'ecran de selection de destination :
  - [ ] Afficher les destinations detectees (top 3-5)
  - [ ] Pour chaque destination : image representante, nom, score de match
  - [ ] Bouton de selection pour chaque destination
  - [ ] Option "Autre destination" si aucune ne convient
- [ ] `[F1]` Animation de transition apres selection
- [ ] `[B]` API GET /analyze/destinations (retourne les destinations detectees)
- [ ] `[B]` API POST /trip/select-destination (enregistre le choix)

### 2.4 Configuration du Voyage - US-07, US-08, US-09, US-10
- [ ] `[F1]` Creer l'ecran de configuration voyage :
  - [ ] Selecteur de dates (date picker calendrier)
    - [ ] Date de depart
    - [ ] Date de retour
    - [ ] Validation (retour > depart)
  - [ ] Champ ville de depart :
    - [ ] Autocomplete avec principales villes/aeroports
    - [ ] Recherche par code IATA ou nom de ville
  - [ ] Selecteur de duree (calcule automatiquement ou manuel)
  - [ ] Selecteur nombre de voyageurs (1 ou 2)
    - [ ] Radio buttons ou stepper
- [ ] `[F1]` Validation du formulaire complet
- [ ] `[F1]` Bouton "Generer mon voyage"
- [ ] `[B]` API POST /trip/configure :
  - [ ] Valide les donnees
  - [ ] Cree l'entree trip_configurations en base
  - [ ] Retourne l'ID de configuration
- [ ] `[B]` Service de geocoding pour les villes (optionnel)
- [ ] `[B]` Liste des aeroports principaux (JSON statique ou API)

### 2.5 Integration API Amadeus (Vols)
- [ ] `[B]` Configurer le SDK Amadeus
- [ ] `[B]` Implementer le service de recherche de vols :
  - [ ] Fonction searchFlights(origin, destination, departDate, returnDate, passengers)
  - [ ] Mapping des codes IATA
  - [ ] Filtrage par prix, duree, escales
- [ ] `[B]` Gerer les differentes classes (eco, business) pour les formules
- [ ] `[B]` Implementer le cache des resultats (eviter appels redondants)
- [ ] `[B]` Gerer les erreurs Amadeus (pas de vol, API down, etc.)
- [ ] `[B]` Parser et formater les resultats :
  - [ ] Compagnie aerienne
  - [ ] Horaires depart/arrivee
  - [ ] Duree
  - [ ] Nombre d'escales
  - [ ] Prix
- [ ] `[B]` API GET /search/flights

### 2.6 Integration API Hotels (Booking/Alternative)
- [ ] `[B]` Choisir et configurer l'API hotels (Booking Affiliate ou alternative)
- [ ] `[B]` Implementer le service de recherche d'hotels :
  - [ ] Fonction searchHotels(destination, checkIn, checkOut, guests, stars)
  - [ ] Filtrage par categorie (3*, 4*, 5* pour les formules)
  - [ ] Filtrage par type (correspond aux preferences detectees)
- [ ] `[B]` Parser et formater les resultats :
  - [ ] Nom de l'hotel
  - [ ] Adresse
  - [ ] Etoiles / categorie
  - [ ] Photo principale
  - [ ] Prix par nuit et total
  - [ ] Lien de reservation
- [ ] `[B]` Implementer le cache des resultats
- [ ] `[B]` API GET /search/hotels

### 2.7 Integration API Activites (GetYourGuide/Viator)
- [ ] `[B]` Configurer l'API activites choisie
- [ ] `[B]` Implementer le service de recherche d'activites :
  - [ ] Fonction searchActivities(destination, dates, categories)
  - [ ] Filtrage par categorie (culture, nature, gastronomie, etc.)
  - [ ] Filtrage par prix
- [ ] `[B]` Parser et formater les resultats :
  - [ ] Nom de l'activite
  - [ ] Description courte
  - [ ] Photo
  - [ ] Duree
  - [ ] Prix par personne
  - [ ] Note moyenne
  - [ ] Lien de reservation
- [ ] `[B]` Implementer la correspondance avec les preferences detectees
- [ ] `[B]` API GET /search/activities

### 2.8 Tests Semaine 2
- [ ] `[ALL]` Tester l'analyse IA sur differentes images
- [ ] `[ALL]` Verifier la qualite des detections (destinations, preferences)
- [ ] `[ALL]` Tester les recherches vols/hotels/activites
- [ ] `[B]` Ecrire les tests pour les services de recherche
- [ ] `[ALL]` Review de code collective

---

## SEMAINE 3 : GENERATION ET PERSONNALISATION

### 3.1 Generation des 3 Formules - US-11, US-12, US-13
- [ ] `[B]` Concevoir la logique de generation des formules :
  ```
  ESSENTIEL (budget) :
  - Vol : economique, escales acceptees
  - Hotel : 3* ou equivalent
  - Activites : 2-3 gratuites ou low-cost

  CONFORT (equilibre) :
  - Vol : economique premium ou business eco
  - Hotel : 4*
  - Activites : 3-4 mix gratuites et payantes

  PREMIUM (luxe) :
  - Vol : business
  - Hotel : 5* ou boutique luxe
  - Activites : 4-5 experiences premium
  ```
- [ ] `[B]` Implementer le service de generation :
  - [ ] Fonction generateProposals(configId) -> [Essentiel, Confort, Premium]
  - [ ] Appel aux 3 APIs de recherche
  - [ ] Selection des meilleures options par formule
  - [ ] Calcul du prix total
- [ ] `[B]` Inclure les activites correspondant aux likes + suggestions populaires
- [ ] `[B]` API POST /trip/generate (lance la generation)
- [ ] `[B]` API GET /trip/proposals/:configId (recupere les formules generees)
- [ ] `[B]` Stocker les formules en base (trip_proposals)

### 3.2 Affichage des Formules - US-11, US-12, US-14
- [ ] `[F1]` Creer l'ecran d'affichage des 3 formules :
  - [ ] 3 cartes horizontales scrollables ou verticales
  - [ ] Pour chaque formule :
    - [ ] Nom (Essentiel / Confort / Premium)
    - [ ] Prix total bien visible
    - [ ] Apercu vol (compagnie, horaires)
    - [ ] Apercu hotel (nom, photo, etoiles)
    - [ ] Nombre d'activites incluses
    - [ ] Bouton "Voir le detail"
- [ ] `[F1]` Animation de chargement pendant la generation (US-14) :
  - [ ] Animation attractive (avion, globe, etc.)
  - [ ] Messages rotatifs ("Recherche des meilleurs vols...", etc.)
  - [ ] Progress bar estimee
- [ ] `[F1]` Gerer le cas ou la generation echoue (message d'erreur, retry)

### 3.3 Detail d'une Formule
- [ ] `[F1]` Creer l'ecran de detail formule :
  - [ ] Section VOL :
    - [ ] Compagnie et numero de vol
    - [ ] Aeroports depart/arrivee
    - [ ] Horaires et duree
    - [ ] Classe de voyage
    - [ ] Prix du vol
  - [ ] Section HOTEL :
    - [ ] Galerie photos (carousel)
    - [ ] Nom et adresse
    - [ ] Etoiles et note
    - [ ] Equipements principaux
    - [ ] Prix par nuit et total
  - [ ] Section ACTIVITES :
    - [ ] Liste des activites incluses
    - [ ] Photo, nom, duree, prix pour chacune
    - [ ] Tag "Correspond a vos likes" ou "Suggestion populaire"
  - [ ] PRIX TOTAL recapitulatif
  - [ ] Bouton "Personnaliser" et "Reserver cette formule"
- [ ] `[F1]` Navigation fluide entre les sections (tabs ou scroll)

### 3.4 Personnalisation Hotel - US-15
- [ ] `[F2]` Creer l'ecran de changement d'hotel :
  - [ ] Liste des hotels alternatifs (meme categorie)
  - [ ] Pour chaque hotel : photo, nom, prix, note
  - [ ] Indication de la difference de prix
  - [ ] Bouton de selection
- [ ] `[B]` API GET /search/hotels/alternatives (hotels meme categorie)
- [ ] `[B]` API POST /trip/proposals/:id/update-hotel
- [ ] `[F2]` Mise a jour du prix total apres changement
- [ ] `[F2]` Animation de confirmation du changement

### 3.5 Personnalisation Activites - US-16
- [ ] `[F2]` Creer l'ecran de gestion des activites :
  - [ ] Liste des activites actuellement incluses
  - [ ] Bouton pour supprimer une activite
  - [ ] Section "Ajouter des activites"
  - [ ] Liste des activites disponibles (non incluses)
  - [ ] Filtre par categorie
  - [ ] Bouton pour ajouter une activite
- [ ] `[B]` API POST /trip/proposals/:id/add-activity
- [ ] `[B]` API DELETE /trip/proposals/:id/remove-activity/:activityId
- [ ] `[F2]` Mise a jour du prix total en temps reel
- [ ] `[F2]` Limite d'activites (optionnel, selon formule)

### 3.6 Recapitulatif Pre-Paiement - US-17
- [ ] `[F2]` Creer l'ecran de recapitulatif :
  - [ ] Resume du voyage (destination, dates, voyageurs)
  - [ ] Detail du vol selectionne
  - [ ] Detail de l'hotel selectionne
  - [ ] Liste des activites selectionnees
  - [ ] Sous-totaux par categorie
  - [ ] PRIX TOTAL final
  - [ ] Conditions generales (lien)
  - [ ] Checkbox acceptation CGV
  - [ ] Bouton "Proceder au paiement"
- [ ] `[F2]` Verifier que toutes les donnees sont correctes avant paiement
- [ ] `[B]` API GET /trip/proposals/:id/summary (recapitulatif complet)

### 3.7 Tests Semaine 3
- [ ] `[ALL]` Tester la generation complete des 3 formules
- [ ] `[ALL]` Verifier la coherence des prix
- [ ] `[ALL]` Tester la personnalisation (changement hotel, activites)
- [ ] `[ALL]` Tester le recapitulatif
- [ ] `[F1]` `[F2]` Tester les animations et transitions
- [ ] `[ALL]` Review de code collective

---

## SEMAINE 4 : PAIEMENT, POST-BOOKING ET FINALISATION

### 4.1 Integration Stripe - US-18
- [ ] `[B]` Configurer Stripe en mode Test
- [ ] `[B]` Implementer la creation de Payment Intent :
  - [ ] API POST /payment/create-intent
  - [ ] Montant = prix total de la formule
  - [ ] Metadata : booking_id, user_id
- [ ] `[B]` Configurer les webhooks Stripe :
  - [ ] payment_intent.succeeded
  - [ ] payment_intent.payment_failed
  - [ ] Endpoint : POST /webhooks/stripe
- [ ] `[F2]` Integrer le SDK Stripe React Native :
  - [ ] Configurer le StripeProvider
  - [ ] Implementer le PaymentSheet
- [ ] `[F2]` Creer l'ecran de paiement :
  - [ ] Affichage du montant
  - [ ] Formulaire carte (via Stripe Elements)
  - [ ] Bouton "Payer X EUR"
  - [ ] Indicateur de chargement pendant le paiement
- [ ] `[F2]` Gerer les erreurs de paiement :
  - [ ] Carte refusee
  - [ ] Probleme reseau
  - [ ] Message d'erreur clair + option de reessayer
- [ ] `[B]` Mettre a jour le statut booking apres paiement reussi

### 4.2 Confirmation Immediate - US-19
- [ ] `[F2]` Creer l'ecran de confirmation :
  - [ ] Animation de succes (checkmark, confettis)
  - [ ] Message "Votre voyage est confirme !"
  - [ ] Resume rapide (destination, dates)
  - [ ] Numero de reservation
  - [ ] Boutons : "Voir mes voyages", "Retour a l'accueil"
- [ ] `[B]` Generer un numero de reservation unique
- [ ] `[B]` Mettre a jour la base : booking.status = 'confirmed'

### 4.3 Email de Confirmation - US-20
- [ ] `[B]` Configurer le service d'email (SendGrid/Resend)
- [ ] `[B]` Creer le template email de confirmation :
  - [ ] Header avec logo TripClick
  - [ ] Salutation personnalisee
  - [ ] Numero de reservation
  - [ ] Details du voyage (destination, dates)
  - [ ] Recapitulatif vol
  - [ ] Recapitulatif hotel
  - [ ] Liste des activites
  - [ ] Prix total paye
  - [ ] Instructions pour acceder aux documents
  - [ ] Contact support
  - [ ] Footer legal
- [ ] `[B]` Implementer l'envoi d'email apres paiement confirme
- [ ] `[B]` Gerer les erreurs d'envoi (retry, log)
- [ ] `[B]` Stocker la date d'envoi : booking.confirmation_sent_at

### 4.4 Section "Mes Voyages" - US-21
- [ ] `[F1]` Creer l'ecran "Mes Voyages" :
  - [ ] Liste des voyages reserves
  - [ ] Pour chaque voyage :
    - [ ] Image de destination
    - [ ] Nom destination
    - [ ] Dates
    - [ ] Statut (a venir, en cours, passe)
    - [ ] Bouton "Voir les details"
  - [ ] Etat vide si aucun voyage ("Planifiez votre premier voyage !")
- [ ] `[B]` API GET /user/bookings (liste des reservations)
- [ ] `[F1]` Creer l'ecran detail d'un voyage reserve :
  - [ ] Toutes les informations de la reservation
  - [ ] Acces aux documents
  - [ ] Countdown avant le depart (optionnel)

### 4.5 Documents de Voyage - US-22
- [ ] `[B]` Concevoir la generation des documents :
  - [ ] Billet d'avion (PDF ou lien externe)
  - [ ] Voucher hotel (PDF)
  - [ ] Vouchers activites (PDF)
- [ ] `[B]` Si APIs fournissent des liens : stocker les URLs
- [ ] `[B]` Si generation interne : implementer generation PDF (via service tiers)
- [ ] `[B]` API GET /bookings/:id/documents
- [ ] `[B]` Stocker les documents dans Supabase Storage
- [ ] `[F1]` Creer l'ecran documents :
  - [ ] Liste des documents disponibles
  - [ ] Bouton "Telecharger" pour chaque
  - [ ] Bouton "Partager"
- [ ] `[F1]` Implementer le telechargement dans l'app
- [ ] `[F1]` Implementer le partage (expo-sharing)

### 4.6 Internationalisation (FR/EN)
- [ ] `[F2]` Configurer i18n (react-i18next ou expo-localization)
- [ ] `[F2]` Creer les fichiers de traduction :
  - [ ] `/i18n/fr.json`
  - [ ] `/i18n/en.json`
- [ ] `[F2]` Traduire tous les textes de l'application :
  - [ ] Ecrans d'authentification
  - [ ] Ecrans Instagram
  - [ ] Ecrans configuration voyage
  - [ ] Ecrans formules et personnalisation
  - [ ] Ecrans paiement et confirmation
  - [ ] Ecrans "Mes Voyages"
  - [ ] Messages d'erreur
  - [ ] Notifications
- [ ] `[B]` Traduire les templates email
- [ ] `[F2]` Creer le selecteur de langue dans les parametres
- [ ] `[F2]` Detecter la langue du systeme par defaut

### 4.7 Ecran Profil et Parametres
- [ ] `[F2]` Creer l'ecran Profil :
  - [ ] Photo de profil (optionnel)
  - [ ] Nom complet
  - [ ] Email
  - [ ] Langue preferee
  - [ ] Compte Instagram lie (oui/non)
  - [ ] Bouton deconnexion Instagram
  - [ ] Bouton deconnexion compte
- [ ] `[F2]` Creer l'ecran Parametres :
  - [ ] Changer la langue
  - [ ] Changer le mot de passe
  - [ ] Supprimer le compte
  - [ ] Mentions legales
  - [ ] Politique de confidentialite
  - [ ] Version de l'app
- [ ] `[B]` API PUT /user/profile (mise a jour profil)
- [ ] `[B]` API DELETE /user (suppression compte)

### 4.8 Tests Finaux et QA
- [ ] `[ALL]` Test complet du parcours de bout en bout :
  1. Inscription
  2. Connexion Instagram (ou fallback)
  3. Analyse des likes
  4. Selection destination
  5. Configuration voyage
  6. Generation des formules
  7. Visualisation et personnalisation
  8. Paiement (mode test Stripe)
  9. Confirmation
  10. Reception email
  11. Acces "Mes Voyages"
  12. Telechargement documents
- [ ] `[ALL]` Tests sur iOS (prioritaire)
- [ ] `[ALL]` Tests sur Android
- [ ] `[ALL]` Tests en francais
- [ ] `[ALL]` Tests en anglais
- [ ] `[ALL]` Tests des cas d'erreur :
  - [ ] Pas de connexion internet
  - [ ] Token Instagram expire
  - [ ] API externe indisponible
  - [ ] Paiement echoue
- [ ] `[D]` Ecrire les tests E2E (Detox ou Maestro)
- [ ] `[ALL]` Corriger tous les bugs identifies

### 4.9 Deploiement et Release
- [ ] `[D]` Configurer EAS Build (Expo Application Services)
- [ ] `[D]` Creer les assets pour les stores :
  - [ ] Icone app (1024x1024)
  - [ ] Splash screen
  - [ ] Screenshots pour App Store (6.5", 5.5")
  - [ ] Screenshots pour Play Store
- [ ] `[D]` Rediger les descriptions stores (FR et EN)
- [ ] `[D]` Creer un compte Apple Developer (si pas deja fait)
- [ ] `[D]` Creer un compte Google Play Developer (si pas deja fait)
- [ ] `[D]` Deployer le backend :
  - [ ] Vercel (recommande pour Next.js)
  - [ ] Variables d'environnement production
  - [ ] Domaine personnalise (optionnel)
- [ ] `[D]` Build iOS pour TestFlight :
  - [ ] `eas build --platform ios`
  - [ ] Upload sur App Store Connect
  - [ ] Distribuer via TestFlight
- [ ] `[D]` Build Android pour tests internes :
  - [ ] `eas build --platform android`
  - [ ] Upload sur Play Console
  - [ ] Distribuer via test interne
- [ ] `[D]` Configurer le monitoring (Sentry pour les crashs)

### 4.10 Documentation et Presentation
- [ ] `[ALL]` Preparer la demo du MVP :
  - [ ] Scenario de demonstration
  - [ ] Compte de test avec donnees
  - [ ] Backup en cas de probleme technique
- [ ] `[D]` Documenter l'architecture technique
- [ ] `[B]` Documenter les APIs (Swagger/OpenAPI)
- [ ] `[ALL]` Preparer les slides de presentation
- [ ] `[ALL]` Repeter la presentation

---

## BONUS (Si temps disponible)

### Ameliorations UX
- [ ] Mode sombre (dark mode)
- [ ] Animations micro-interactions
- [ ] Haptic feedback
- [ ] Onboarding tutorial

### Ameliorations Fonctionnelles
- [ ] Sauvegarde de formules en favoris
- [ ] Partage d'une formule par lien
- [ ] Comparaison de formules cote a cote
- [ ] Historique des analyses

### Ameliorations Techniques
- [ ] Tests unitaires complets (>80% coverage)
- [ ] CI/CD avec GitHub Actions
- [ ] Monitoring et alertes
- [ ] Analytics (Mixpanel, Amplitude)

---

## CHECKLIST VALIDATION MVP

Avant de considerer le MVP comme termine, verifier :

- [ ] Un utilisateur peut creer un compte et se connecter
- [ ] Un utilisateur peut lier son compte Instagram (ou utiliser le fallback)
- [ ] L'application analyse les likes et propose des destinations
- [ ] L'utilisateur peut configurer son voyage (dates, depart, duree, voyageurs)
- [ ] L'application genere 3 formules de voyage coherentes
- [ ] L'utilisateur peut personnaliser sa selection (hotel, activites)
- [ ] L'utilisateur peut payer en une transaction (mode test OK)
- [ ] L'utilisateur recoit une confirmation
- [ ] L'utilisateur peut acceder a ses documents de voyage
- [ ] L'application fonctionne en francais ET en anglais
- [ ] L'application fonctionne sur iOS ET Android

---

**Document genere le** : Janvier 2026
**Projet** : TripClick MVP
**Equipe** : 4 personnes
