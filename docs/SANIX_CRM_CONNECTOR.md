# Connexion SANIX CRM

La fonction Edge `lead` transmet les demandes de contact acheteur au CRM après leur enregistrement local.

Secrets à ajouter dans le projet Supabase CI-LeGrenier (Edge Functions → Secrets) :
- `SANIX_CRM_WEBHOOK_URL` : `https://izgpvhwhbrgeagjfhfli.supabase.co/functions/v1/crm-legrenier`
- `SANIX_CRM_WEBHOOK_SECRET` : secret aléatoire fort partagé avec le projet SANIX CRM.

Le secret doit être identique à `LE_GRENIER_WEBHOOK_SECRET` dans SANIX CRM. Ne jamais le mettre dans le code client, le dépôt Git ou une URL publique.

Le transfert est signé HMAC-SHA256 avec horodatage. Un échec CRM ne bloque pas l'enregistrement du lead sur CI-LeGrenier ; la réponse indique `crm_sync: "en_attente"` ou `"non_configure"`. Le CRM dédoublonne les événements et les contacts par téléphone.
