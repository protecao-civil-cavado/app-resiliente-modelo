# App Resiliente · modelo para os municípios

Aplicação web instalável (PWA) de autoproteção para a população. Cada município adapta-a ao seu território e dá-lhe o nome do concelho: **Amares Resiliente**, **Esposende Resiliente**, e assim por diante.

Inclui:
- avisos do IPMA e avisos do município, publicados a partir do painel CCOM;
- previsão meteorológica e perigo de incêndio rural;
- kits de emergência (mochila, casa, carro, animais) com validades;
- o plano de emergência familiar e o cartão de emergência;
- guias de antes, durante e depois para cada risco, e os riscos do concelho;
- contactos úteis e as Unidades Locais de Proteção Civil (Juntas).

Está traduzida em nove línguas: português, inglês, espanhol, francês, hindi, nepalês, urdu, chinês e ucraniano.

A app não tem servidor nem recolhe dados pessoais: o plano familiar e os kits ficam só no telemóvel de cada pessoa.

> Os conteúdos de autoproteção seguem as recomendações da ANEPC. Reveja-os com o seu SMPC antes de divulgar a app. Cada município é responsável pela sua versão.

## Como está organizada

| Ficheiro | O que é | Altera-se? |
|---|---|---|
| `index.html`, `lang-*.js`, `privacidade*`, `sw.js`, ícones | A app, comum a todos os municípios | **Não.** As melhorias chegam pelo modelo |
| `config.js` | Nome, contactos, riscos do concelho, logótipo | **Sim**, na sua cópia |
| `manifest.webmanifest` | Nome da app instalada no telemóvel | **Sim**, na sua cópia |
| `ulpc.json` | Juntas de Freguesia (Unidades Locais de Proteção Civil) e respetivos contactos | **Sim** |
| `bombeiros.json` | Corpos de bombeiros do concelho e freguesia prioritária de cada um | **Sim** |
| `avisos.json` | Avisos do município (o painel CCOM escreve-o) | Pelo painel |
| `municipios/` | Pacotes prontos para Amares, Barcelos, Esposende, Terras de Bouro e Vila Verde | Copiar para a raiz |

## Começar

Siga o **[GUIA.md](GUIA.md)**.

## Propor melhorias

Use **Issues → New issue** e escolha o formulário. Veja o [CONTRIBUTING.md](CONTRIBUTING.md).

## Autoria e licença

© 2026 **Coordenador Municipal de Proteção Civil de Braga**. A app foi criada originalmente como *Braga Resiliente*.

Licenciado ao abrigo da **Licença Pública da União Europeia (EUPL), versão 1.2**: ver [LICENSE](LICENSE). Pode usar, copiar, adaptar e redistribuir a app, desde que mantenha este aviso de autoria e a mesma licença nas versões que distribuir.
