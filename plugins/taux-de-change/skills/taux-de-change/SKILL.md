---
name: taux-de-change
description: Convertir un montant d'une devise à une autre au taux officiel du jour (Banque centrale européenne). Use when the user asks how much an amount is worth in another currency, asks for today's exchange rate, or mentions euros, dollars, livres, francs suisses, yens or another currency with an amount to convert.
---

# Taux de change

Le taux d'une devise change chaque jour : ne jamais le donner de mémoire. Toujours appeler l'outil MCP `convertir` du serveur `taux-de-change`.

## Comment faire

1. Repérer le montant, la devise de départ et la devise d'arrivée. Les traduire en codes ISO à 3 lettres (euro = EUR, dollar américain = USD, livre sterling = GBP, franc suisse = CHF, yen = JPY).
2. Appeler `convertir(montant, de, vers)`. Pour plusieurs devises d'arrivée, un appel par devise.
3. Si la devise est refusée, appeler `devises` et proposer la plus proche, ou dire qu'elle n'est pas publiée par la BCE.

## Comment répondre

- Le résultat d'abord, arrondi à 2 décimales et écrit à la française : « 2 500 € font 2 706,75 $ ».
- Puis une ligne : le taux appliqué et sa date (« taux BCE du 3 décembre 2026 »).
- Rappeler, seulement si l'utilisateur prépare un paiement réel, que sa banque appliquera son propre taux et ses frais.
