# Development

Useful commands:

```sh
npm install
npm run lint
npm run build
npm test
npm run verify:pack
```

The project is TypeScript, ESM, and uses a dynamic Homebridge platform.

Keep the implementation lightweight:

- no private Homebridge UI APIs;
- no command execution;
- no external log sources;
- no telemetry.

---

# Développement

Commandes utiles :

```sh
npm install
npm run lint
npm run build
npm test
npm run verify:pack
```

Le projet est écrit en TypeScript, en ESM, avec une plateforme dynamique Homebridge.

L'implémentation doit rester légère :

- aucune API privée de Homebridge UI ;
- aucune exécution de commande ;
- aucune source de logs externe ;
- aucune télémétrie.
