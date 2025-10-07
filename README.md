# 🧠 Exercício 3
 
Você vai criar a **estrutura base de um site informativo**, utilizando **divs, classes, imagens e um vídeo incorporado do YouTube**.  
Ainda **não aplicaremos CSS** — o foco aqui é montar o HTML corretamente para que, no próximo exercício, possamos aprender a **estilizar** essa página.

---

## 🧩 Objetivo do Exercício

O objetivo é **criar a base em HTML** de uma página chamada **“Nossos Mares”**, que apresenta informações sobre a importância da preservação dos oceanos e a reciclagem de resíduos.

Neste exercício, você vai praticar:

- A criação de **seções com `<div>`** e **classes**  
- O uso de **imagens organizadas em uma pasta (`img/`)**  
- A inserção de um **vídeo do YouTube com `<iframe>`**  
- A estruturação de **títulos, parágrafos e imagens** dentro de cada seção  

---

## 💻 Código do Exercício

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Exercicio 3 </title>
</head>
<body>
    <div class="header">
        <h1>Nossos Mares</h1>
        <p>Saiba como selecionar os seus resíduos para você não deixar o seu lixo ir parar no mar.</p>
        <img src="img/headerbanner.jpg" alt="Imagem de um mar" width="100%" height="300">          
    </div>

    <div class="video">
        <iframe width="800" height="500" src="https://www.youtube.com/embed/ju_2NuK5O-E" title="Plastic Ocean" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
        <h5>Projeto 14 - Vida na Água</h5>
        <p>O projeto Nossos Mares é uma iniciativa da ONG Oceana que tem como objetivo conscientizar a população sobre a importância de preservar os oceanos e combater a poluição marinha. 
            Através de campanhas educativas, eventos e ações de limpeza, o Nossos Mares busca engajar a sociedade na proteção dos ecossistemas marinhos e na promoção de práticas sustentáveis. 
            Lorem ipsum dolor sit amet consectetur adipisicing elit. Laborum ad neque minus quo aspernatur ratione iure voluptatibus corporis odio rem! Lorem ipsum dolor sit, amet consectetur 
            adipisicing elit. Sunt, debitis.</p>
    </div>

    <div class="residuos">
        <h1>Seleção de resíduos e seus recicláveis</h1>

        <img src="img/folha-de-papel.png" alt="Imagem de reciclagem" width="100px" height="100px">
        <h5>Papéis</h5>    
        <p>Praticamente todos os tipos são recicláveis, inclusive caixas do tipo longa-vida e de papelão, papel laminado, nota fiscal, envelope.</p>

        <img src="img/garrafas-de-vinho.png" alt="Imagem de vidro" width="100px" height="100px">
        <h5>Vidros</h5>
        <p>O vidro pode ser infinitamente reciclado e praticamente todos os tipos são recicláveis, exceto lâmpadas, cristais, espelhos, vidros temperados, louça, cerâmica, porcelana, óculos, pirex e vidros especiais, como tampo de forno e micro-ondas.</p>

        <img src="img/lata-de-cerveja.png" alt="Imagem de metal" width="100px" height="100px">
        <h5>Metais</h5>
        <p>São recicláveis: enlatados, ferragens, arames, chapas, canos, parafusos, cobre e alumínio. Como curiosidade, uma única lata de alumínio economiza energia suficiente para manter uma TV ligada durante três horas.</p>
        
        <img src="img/plastico.png" alt="Imagem de plástico" width="100px" height="100px">
        <h5>Plásticos</h5>
        <p>Praticamente todo tipo de plástico é reciclável. Não se recicla: adesivos, acrílico e cabos de panelas. Saiba que para cada 100 toneladas de plástico reciclado economiza-se 1 tonelada de petróleo.</p>
    </div>
</body>
</html>
```
---
🖼️ Resultado Esperado

A página exibirá:
- 1.Um título principal e uma imagem de cabeçalho (banner do mar)
- 2.Um vídeo do YouTube com explicações sobre o tema “Plastic Ocean”
- 3.Um texto informativo sobre o projeto e a preservação dos mares
- 4.Uma seção com ícones e descrições sobre diferentes tipos de resíduos recicláveis:
-- Papéis
-- Vidros
-- Metais
-- Plásticos
---
##📁 Estrutura do Projeto
```
exercicio-3/
│
├── index.html
├── estilos.css          ← (arquivo CSS ainda não utilizado)
│
└── img/
    ├── headerbanner.jpg
    ├── folha-de-papel.png
    ├── garrafas-de-vinho.png
    ├── lata-de-cerveja.png
    └── plastico.png
```
---
🚀 Como Visualizar

- 1.Baixe ou clone este repositório.
- 2.Abra o arquivo index.html em seu navegador (clique duas vezes sobre ele).
- 3.O arquivo estilos.css ainda não está sendo usado, então o foco é apenas ver a estrutura HTML.

📚 O Que Aprendemos Aqui

- Como organizar o HTML em seções com div e classes
- Como estruturar conteúdo multimídia (texto, imagem e vídeo)
- A importância de manter arquivos e imagens organizados em pastas
- A preparação de uma página HTML para receber estilos CSS futuramente

---
