# Dino Apocalypse

Projeto inicial de mod para Minecraft Java 1.20.1 com Forge 47.x.

## Compilação pelo GitHub Actions

1. Crie um repositório no GitHub.
2. Envie todos os arquivos desta pasta para a branch `main`.
3. Abra a aba **Actions**.
4. Selecione **Build Dino Apocalypse** e clique em **Run workflow** (ou faça um push).
5. Quando terminar, abra a execução e baixe o artefato `DinoApocalypse-1.20.1-Forge`.

O JAR compilado ficará dentro de `build/libs/`.

## Ambiente local

- Java 17
- Gradle 8.8
- Minecraft 1.20.1
- Forge 47.3.0

## Estado atual

Esta é a base compilável do projeto: registro do mod, aba criativa e um item de teste (Fragmento de Fóssil).
Ainda não contém dinossauros, modelos, animações ou integração com JEI/GeckoLib. Essas partes serão adicionadas em etapas, verificando as versões e dependências compatíveis antes de ativá-las.
