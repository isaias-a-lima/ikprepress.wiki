# Guides and Concepts
This page provides a development guide and describes the main concepts used in the project.

## Clean Architecture

A Clean Architecture é uma filosofia de design de software que visa separar as preocupações do sistema em camadas independentes.

No diagrama clássico da Clean Architecture, as dependências apontam para o interior. As camadas mais internas (Entities e Use Cases) não conhecem nada sobre as camadas externas (Controllers, Gateways, Presenters, UI, Database). Essa inversão de dependências é um princípio chave para alcançar os benefícios mencionados.

![image](https://github.com/user-attachments/assets/a157ccd9-d7ec-4fd9-ba77-a35d51291c56)


Em resumo, a Clean Architecture busca criar sistemas robustos, manuteníveis e adaptáveis a mudanças, focando na separação clara das responsabilidades e na independência das camadas de software.

## CD - Continuous Delivery