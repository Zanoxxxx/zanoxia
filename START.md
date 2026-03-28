Guide de lancement local — ZanoxIA                                             
                                                                                
 Prérequis                                                                      

 - .env rempli dans zanoxia-api/
 - .env rempli dans zanoxia-app/ et zanoxia-admin/
 - Migration SQL exécutée dans Supabase

 Ordre de lancement (3 terminaux)

 Terminal 1 — API NestJS (port 3000)

 cd zanoxia-api
 lsof -ti:3000 | xargs kill -9
 npm run start:dev
 # Swagger → http://localhost:3000/api

 Terminal 2 — Admin Next.js (port 3001)

 cd zanoxia-admin
 npm run dev
 # Dashboard → http://localhost:3001

 Terminal 3 — App Expo (port 8081)

 cd zanoxia-app
 npx expo start
 # Scanner le QR code avec Expo Go (iOS/Android)
 # ou appuyer sur 'w' pour ouvrir dans le navigateur

 Webhooks (Vapi + Stripe) en local

 Les webhooks nécessitent une URL publique. Installer ngrok :
 brew install ngrok
 ngrok http 3000
 # Copier l'URL https://xxxx.ngrok.io dans :
 # - Vapi dashboard → webhook URL : https://xxxx.ngrok.io/agent/vapi-webhook
 # - Stripe dashboard → webhook URL :
 https://xxxx.ngrok.io/subscriptions/webhook

 Vérification que tout tourne

 - API : curl http://localhost:3000/api → page Swagger
 - Admin : ouvrir http://localhost:3001 → page login
 - App : QR code dans le terminal Expo