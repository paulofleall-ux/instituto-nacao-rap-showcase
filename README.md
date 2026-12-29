# Instituto Nação Rap

**Portal institucional e painel de gestão de conteúdo** · Palmas, TO

Projeto de desenvolvimento full stack para reunir as atividades esportivas e culturais do Instituto, o arquivo de notícias e os canais de contato em uma experiência responsiva.

![Página inicial com banner, modalidades e notícias](desktop.png)

## O desafio

Quem visita o site precisa encontrar horários, fotos e informações das atividades. Quem mantém o portal precisa atualizar esse conteúdo sem editar código. Organizei a página inicial por modalidade e conectei as seções públicas a um painel administrativo.

## Experiência no celular

<img src="mobile.jpg" width="300" alt="Versão móvel da página inicial com navegação, banner e acesso ao Instituto">

O banner combina navegação manual, reprodução automática e controle de pausa. Quando o dispositivo indica preferência por movimento reduzido, a apresentação começa pausada.

## Desenvolvimento

| Área | Implementação |
| --- | --- |
| Interface | Laravel Blade, CSS responsivo, JavaScript e fontes hospedadas localmente |
| Gestão editorial | Notícias com rascunhos, agenda, destaques e cadastro de parceiros |
| Galeria | Envio de várias imagens e visualização ampliada |
| Atendimento | Formulário com mensagens disponíveis no painel autenticado |
| Dados | PHP 8.2, Laravel 12, SQLite e importação de textos do WordPress via XML |
| Verificação | Testes de autenticação, publicação, upload e contato |

## Migração de conteúdo

A primeira etapa reuniu 50 registros de notícias com links para o arquivo original, 38 imagens da galeria e 11 marcas de parceiros. O importador permite completar os textos a partir de uma exportação do WordPress, preservando matérias já editadas no painel.

---

Projeto em desenvolvimento. As capturas mostram a versão local. O código-fonte permanece privado. As fotografias e marcas exibidas pertencem aos respectivos titulares.