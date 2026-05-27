html_content = """<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>README - Projeto Agrinho GitHub</title>
    <style>
        @page {
            size: A4;
            margin: 18mm 15mm;
            background-color: #f7f9f6;
        }
        body {
            font-family: 'Arial', sans-serif;
            color: #2e3d30;
            line-height: 1.5;
            margin: 0;
            padding: 0;
        }
        .header-banner {
            background-color: #1b4332;
            color: #ffffff;
            margin: -18mm -15mm 25px -15mm;
            padding: 30px 15mm;
            text-align: center;
            border-bottom: 5px solid #40916c;
        }
        .header-banner h1 {
            font-size: 24pt;
            margin: 0 0 8px 0;
            font-weight: bold;
            letter-spacing: 0.5px;
        }
        .header-banner p {
            font-size: 11pt;
            margin: 0;
            color: #d8f3dc;
            font-style: italic;
        }
        h2 {
            font-size: 15pt;
            color: #1b4332;
            border-left: 5px solid #52b788;
            padding-left: 10px;
            margin-top: 25px;
            margin-bottom: 12px;
            page-break-after: avoid;
        }
        h3 {
            font-size: 12pt;
            color: #2d6a4f;
            margin-top: 15px;
            margin-bottom: 8px;
            page-break-after: avoid;
        }
        p, li {
            font-size: 10.5pt;
            text-align: justify;
        }
        ul, ol {
            margin-top: 5px;
            margin-bottom: 15px;
            padding-left: 20px;
        }
        li {
            margin-bottom: 6px;
        }
        .code-box {
            background-color: #ffffff;
            border: 1px solid #e0e5e0;
            border-left: 4px solid #74c69d;
            padding: 12px 15px;
            font-family: 'Courier New', Courier, monospace;
            font-size: 9.5pt;
            color: #1b4332;
            margin: 15px 0;
            white-space: pre-wrap;
            page-break-inside: avoid;
        }
        .info-note {
            background-color: #e8f5e9;
            border-radius: 4px;
            padding: 12px 15px;
            margin: 15px 0;
            border: 1px solid #c8e6c9;
            page-break-inside: avoid;
        }
        .info-note p {
            margin: 0;
            font-size: 10pt;
            color: #1b5e20;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
            page-break-inside: avoid;
        }
        th, td {
            border: 1px solid #d2dad2;
            padding: 10px;
            text-align: left;
            font-size: 10pt;
        }
        th {
            background-color: #2d6a4f;
            color: white;
            font-weight: bold;
        }
        tr:nth-child(even) {
            background-color: #f1f5f2;
        }
        .tag-badge {
            background-color: #40916c;
            color: white;
            padding: 2px 6px;
            border-radius: 3px;
            font-size: 8.5pt;
            font-weight: bold;
            display: inline-block;
        }
    </style>
</head>
<body>

    <div class="header-banner">
        <h1>Documentação de Projeto para o Concurso Agrinho</h1>
        <p>Estrutura Pronta de README.md para Repositórios do GitHub (Robótica e Programação)</p>
    </div>

    <p>Para obter uma nota excelente na avaliação do <strong>Concurso Agrinho (Categoria Programação/Robótica)</strong>, a organização e a documentação do código no GitHub são fundamentais. Os avaliadores utilizam o arquivo <code>README.md</code> para entender os objetivos, o impacto social e as tecnologias aplicadas na sua solução.</p>
    
    <p>Abaixo, você encontrará o modelo ideal estruturado em formato Markdown pronto para ser copiado e colado no seu repositório, seguido pelas instruções de uso.</p>

    <h2>1. Modelo de README.md Prontinho para Copiar</h2>
    <p>Substitua os textos entre colchetes <code>[ ]</code> com os dados reais da sua equipe e do seu projeto.</p>

    <div class="code-box"># 🌾 [Nome do seu Projeto - Ex: AgroInova / EcoIrriga]

&lt;p align="center"&gt;
  &lt;b&gt;Projeto desenvolvido para o Concurso Agrinho 2026&lt;/b&gt;&lt;br&gt;
  &lt;i&gt;Tema: "Agro forte, futuro sustentável: equilíbrio entre produção e meio ambiente"&lt;/i&gt;
&lt;/p&gt;

## 📋 Sobre o Projeto
O **[Nome do Projeto]** é uma solução digital criada com o objetivo de unir tecnologia, sustentabilidade e eficiência no campo. Através desta plataforma/sistema, buscamos resolver o problema de [explique brevemente o problema, ex: desperdício de água na irrigação de pequenas propriedades / falta de canal direto de venda do pequeno produtor].

Este projeto foi construído integrando os conhecimentos adquiridos nas aulas de programação e robótica, visando gerar um impacto real e positivo na nossa comunidade agrícola local.

## 🚀 Funcionalidades Principais
- **[Funcionalidade 1]:** [Exemplo: Dashboard interativo para monitoramento de umidade do solo].
- **[Funcionalidade 2]:** [Exemplo: Sistema de alertas automáticos via interface web].
- **[Funcionalidade 3]:** [Exemplo: Layout 100% responsivo e adaptado para produtores rurais acessarem pelo celular].
- **♿ Acessibilidade:** O site conta com navegação facilitada, alto contraste e suporte a leitores de tela para garantir a inclusão de todos os usuários.

## 🛠️ Tecnologias Utilizadas
O projeto foi desenvolvido utilizando as seguintes ferramentas e linguagens:
- **HTML5** - Estruturação de conteúdo.
- **CSS3** - Estilização moderna e responsiva.
- **JavaScript** - Lógica, interatividade e integração de dados.
- *[Se houver]* **Arduino / Micro:bit** - Para coleta de dados de sensores físicos no campo.

## 👥 Equipe e Créditos
Este projeto não seria possível sem a colaboração e orientação da nossa equipe:
- **Estudante 1:** [Seu Nome Completo] - [Sua Função, ex: Desenvolvedor Front-end]
- **Estudante 2:** [Nome do Colega] - [Sua Função, ex: Designer de Interface]
- **Estudante 3:** [Nome do Colega] - [Sua Função, ex: Pesquisador de Campo]
- **Estudante 4:** [Nome do Colega] - [Sua Função, ex: Documentação]
- **Professor(a) Orientador(a):** [Nome do Professor]
- **Instituição:** [Nome do Colégio Estadual / Escola]
- **Cidade:** [Sua Cidade - PR]

## 🔧 Como Executar o Projeto Localmente
Se você quiser testar o projeto no seu computador, siga os passos abaixo:

1. Clone este repositório:
