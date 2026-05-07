# Briefing Somatech · Selectus

Página estática para coleta de briefing do projeto Landing Page Somatech.
Single file HTML, sem dependências de build, pronto para deploy no Vercel ou qualquer servidor estático.

## Como funciona

A página renderiza 11 seções de briefing dinamicamente a partir de um array em JS. Cada resposta digitada é salva automaticamente no `localStorage` do navegador do cliente. Ao final, ele clica em **Exportar** e baixa um arquivo `.md` com todas as respostas formatadas, que devolve para a equipe Selectus pelo WhatsApp.

Nenhuma resposta sai do navegador do cliente sem ação dele. Privacidade total.

## Stack

* HTML5 + CSS custom (sem framework)
* Vanilla JavaScript
* Google Fonts (Fraunces + Manrope + JetBrains Mono)
* `localStorage` para persistência local

## Estrutura de seções

```
01. Sobre a Somatech
02. Os cursos oferecidos (bloco repetível por curso)
03. O cliente ideal
04. Concorrência e posicionamento
05. Diferenciais reais (mecanismo único)
06. Equipe e instrutores
07. Provas, depoimentos e cases
08. Garantias, suporte e políticas
09. Material visual e identidade da marca
10. Contato e Call-to-Action
11. Visão e referências
```

## Deploy no GitHub + Vercel

### Passo 1, subir para o GitHub

1. Crie um repositório novo em github.com/new
2. Nomeie como `briefing-somatech` e marque como Public
3. Faça upload dos arquivos `index.html` e `README.md`
4. Commit

### Passo 2, conectar no Vercel

1. Acesse vercel.com e faça login com sua conta GitHub
2. Clique em *Add New Project*
3. Selecione o repositório `briefing-somatech`
4. Framework Preset: *Other*
5. Clique em *Deploy*

Em ~30 segundos sua URL fica pronta no formato:
`https://briefing-somatech.vercel.app`

### Passo 3 (opcional), domínio personalizado

Se quiser uma URL mais profissional tipo `briefing.selectus.com.br`:

1. No painel do projeto Vercel, vá em *Settings → Domains*
2. Adicione o domínio desejado
3. Configure o DNS conforme instruções do Vercel

## Como personalizar

### Trocar texto da capa, intro ou rodapé

Edite direto no HTML, nas seções:

* `<section class="hero">` para a capa
* `<div class="intro-block">` para o bloco de introdução
* `<footer class="site-footer">` para o rodapé

### Trocar perguntas

As perguntas estão no objeto `SECTIONS` no `<script>` no final do arquivo.

Cada seção tem o formato:

```js
{
  id: 'identificador-unico',
  title: 'Título da Seção',
  intro: 'Descrição da seção',
  questions: [
    {
      id: '1.1',
      label: 'A pergunta em si',
      why: 'Por que esta pergunta importa (opcional)',
      rows: 4
    }
  ]
}
```

A seção 02 (cursos) tem comportamento especial (`isCourseSection: true`), permitindo o cliente adicionar quantos blocos de curso ele quiser.

### Trocar paleta

Tudo está em CSS variables no topo do `<style>`:

```css
:root {
  --verde-profundo: #2F3E25;
  --verde-marca: #4A5D3A;
  --laranja: #E87B2B;
  --creme: #F6F2E8;
  ...
}
```

Mude os hex e a página inteira atualiza.

## Limpar respostas (debug)

Para resetar o briefing em um navegador, abra o console do navegador (F12) e execute:

```js
localStorage.removeItem('briefing_somatech_v1');
location.reload();
```

## Checklist de qualidade antes de enviar para o cliente

* [ ] Testar o preenchimento em mobile e desktop
* [ ] Testar a exportação .md, conferir se sai formatado certo
* [ ] Adicionar e remover blocos de curso, conferir comportamento
* [ ] Limpar localStorage antes do envio final
* [ ] Configurar domínio personalizado no Vercel (opcional, mas recomendado)
* [ ] Mandar o link para si mesmo no WhatsApp e abrir, confirmar visual no celular

---

Selectus · Crescimento Operacional
