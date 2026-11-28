# VSCodroid (backup)

Cópia de segurança de [rmyndharis/VSCodroid](https://github.com/rmyndharis/VSCodroid), licença MIT
(o LICENSE e o NOTICE originais estão nos branches `upstream/*`).

- `upstream/main` e os demais `upstream/*`: cópia fiel dos branches do autor, atualizada todo dia.
- Tags e **Releases**: cópia das releases do autor, com APKs, o servidor VS Code (`server-*`) e as toolchains.
- `main`: só este README e o workflow de sincronização (`.github/workflows/espelhar.yml`).

## Se o projeto original acabar

1. Crie um branch de trabalho a partir de `upstream/main`.
2. Aponte o build para este repo: `REPO=pedrofreitasjr/vscodroid-backup ./scripts/fetch-vscode-oss.sh`.
3. Troque os links de `rmyndharis/VSCodroid` no app (ex.: `ToolchainRegistry.kt`, wheels do Python) para este repo.
4. Compile e assine com uma chave própria (o APK não instala por cima da versão da Play Store: faça backup e reinstale).
