# Telegram Bot - Package de Déploiement Render.com

## Déploiement sur Render.com

### Étapes de déploiement :

1. **Créer un compte sur Render.com**
2. **Créer un nouveau Web Service**
3. **Connecter ce repository**
4. **Configurer les variables d'environnement :**
   - `BOT_TOKEN` : Votre token Telegram (à définir dans Render Dashboard)
   - `PORT` : Sera automatiquement défini par Render
   - `WEBHOOK_URL` : URL de votre service Render + /webhook

### Configuration automatique :
- ✅ Port 10000 configuré
- ✅ Gunicorn optimisé pour la production
- ✅ Health check configuré
- ✅ Variables d'environnement sécurisées

### Fonctionnalités incluses :
- 🔮 Système de prédictions avancé
- ✅ Vérification séquentielle (0, +1, +2, +3)
- 📝 Édition des messages (pas de nouveaux messages)
- 🔒 Système d'autorisation
- 📊 Redirection de canaux
- ⏰ Cooldown configurable

Le bot est prêt pour la production !