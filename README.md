# MyScope

Le scope d'entraînement du secouriste (ASSDCA) : simulation d'un moniteur multiparamétrique sur tablette tactile.

**Simulation uniquement, ce n'est pas un dispositif médical.** Les valeurs des scénarios et les effets des gestes sont indicatifs et à valider avec les référentiels en vigueur.

## Utilisation
1. Ouvrir le site sur les deux tablettes (avec Internet).
2. Tablette des secouristes : « Écran scope ». Un code de séance à 6 caractères s'affiche en haut.
3. Tablette du formateur : saisir ce code, puis « Télécommande ».

La liaison utilise [PeerJS](https://peerjs.com) (licence MIT, voir LICENSE-peerjs) : un serveur public met les tablettes en relation, puis les données passent entre elles. Aucune donnée personnelle ne doit être saisie.
