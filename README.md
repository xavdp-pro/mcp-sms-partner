# MCP SMS Partner Server

Serveur MCP pour envoyer des SMS via l'API SMS Partner (service français).

## Configuration

Ajouter la clé API dans `/apps/aj8/app/.env` :

```bash
SMS_PARTNER_API_KEY=votre_cle_api
```

## Outils MCP disponibles

| Outil | Description |
|-------|-------------|
| `sms_send` | Envoyer un SMS à un numéro |
| `sms_send_bulk` | Envoyer un SMS à plusieurs numéros |
| `sms_credits` | Vérifier le solde de crédits |
| `sms_status` | Statut d'un SMS envoyé |
| `sms_history` | Historique des SMS envoyés |
| `sms_replies` | Réponses SMS reçues |
| `sms_stop_list` | Liste des numéros STOP |
| `sms_add_stop` | Ajouter un numéro en STOP |

## Exemples d'utilisation

### Envoyer un SMS
```json
{
  "phone": "33612345678",
  "message": "Bonjour, ceci est un test depuis AJ8",
  "sender": "AJ8"
}
```

### Envoyer à plusieurs numéros
```json
{
  "phones": ["33612345678", "33698765432"],
  "message": "Message groupé",
  "sender": "AJ8"
}
```

## Tarifs SMS Partner

- France : ~0.045€/SMS
- International : variable selon pays
- Crédits prépayés

## Documentation API

- Site : https://www.smspartner.fr/
- API Doc : https://docpartner.dev/

---

## Support

If you find this project useful and would like to support its development, you can buy me a coffee:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/xavdp)
