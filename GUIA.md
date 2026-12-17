# Guia de instalação da app Resiliente

Precisa de uma **conta GitHub** do serviço, que pode ser a mesma do painel CCOM, e de uma **organização** gratuita só para a app (ver o ponto 1). Conte com cerca de 30 minutos, mais o tempo de recolher os contactos.

## 1. Escolher o endereço e fazer a sua cópia

**O painel e a app não devem partilhar o mesmo endereço** (`<nome>.github.io`). Se partilharem:
- com a app no endereço principal e o painel numa pasta dentro dele, o telemóvel que já tenha a app pode recusar a instalação do painel, com a mensagem de que a aplicação já está instalada;
- as duas usam o mesmo armazenamento do navegador, e uma falha na app pública pode expor a sessão do painel.

A solução é criar duas **organizações** no GitHub, uma para cada. São gratuitas e ficam ambas na conta do serviço, com o mesmo utilizador e a mesma palavra-passe:

| | Organização (exemplo) | Nome do repositório | Endereço |
|---|---|---|---|
| Painel CCOM | `ccom-amares` | `ccom-amares.github.io` | `https://ccom-amares.github.io/` |
| App Resiliente | `amares-resiliente` | `amares-resiliente.github.io` | `https://amares-resiliente.github.io/` |

Decida os endereços antes de divulgar a app. Os dados de cada pessoa (plano familiar, kits) ficam guardados no telemóvel e não passam para um endereço novo.

1. **Crie a organização da app.** Entre no GitHub com a conta do serviço, abra `github.com/account/organizations/new?plan=free`, escreva o nome da organização e o email do serviço e conclua. Não precisa de convidar ninguém. Se o nome já estiver ocupado, escolha outro parecido.
2. Abra `github.com/protecao-civil-cavado/app-resiliente-modelo` e carregue em **Fork**. Em *Owner* escolha a **organização da app**, em *Repository name* escreva `<organização>.github.io` e carregue em **Create fork**. A app fica em `https://<organização>.github.io/`.
3. Em **Settings → Pages**, escolha `main` e `/ (root)`, e carregue em **Save**.

## 2. Pôr a configuração do seu concelho

Copie para a raiz da sua cópia os ficheiros de `municipios/<concelho>/`: `config.js`, `manifest.webmanifest`, `ulpc.json`, `bombeiros.json` e `avisos.json`. Faça-o com **Add file → Upload files** e depois **Commit changes**.

## 3. Completar o `config.js`

Abra o `config.js` e carregue no lápis (**Edit**).

| Campo | O que pôr |
|---|---|
| `municipio`, `de`, `nome` | Nome do concelho, a preposição ("de", "do", "da") e o nome da app |
| `telMunicipal` | Número de emergência municipal, se existir. Vazio = não aparece |
| `smpc` | Telefone, email e descrição do SMPC. **Os valores gerados são os contactos gerais do município: substitua-os pelos do SMPC** |
| `hospital` | Nome e telefone geral do hospital de referência |
| `cruzVermelha` | Telefone e descrição da delegação, se houver |
| `policiaMunicipal` | `{ "tel": "...", "desc": "..." }` se o município tiver polícia municipal; `null` se não tiver |
| `sobrantes` | Serviço municipal de recolha ou destroçamento de sobrantes: `{ "nome", "email", "desc" }`, ou `null` |
| `riscos` | O que dizer de cada risco no seu concelho. Exemplo: `{ "cheias": "Sobretudo junto ao Cávado e ao Homem." }` |
| `riscosExcluir` | Riscos que não se aplicam ao concelho. Exemplo: `["sismo"]` |
| `ipmaLocal`, `ipmaLocalNome` | Local da previsão diária do IPMA (o IPMA só a publica para as capitais de distrito) |
| `logos` | Imagem com o brasão e o logótipo do SMPC (por exemplo `logos.png`, carregada na raiz) |

Os textos próprios do município (descrições, riscos) aparecem em português em todas as línguas. O resto da app aparece traduzido.

## 4. Juntas e bombeiros

- **`ulpc.json`** já traz as freguesias do concelho. Preencha `contacto` e `email` de cada Junta. Use só contactos institucionais, porque o ficheiro é público.
- **`bombeiros.json`**: acrescente os corpos de bombeiros com `id`, `nome`, `contacto`, `morada`, `lat` e `lon`. Em `freguesias` pode indicar o corpo prioritário de cada freguesia, por exemplo `{"Bico": "voluntarios"}`. Com coordenadas, a app oferece "Qual é o mais próximo de mim?".

## 5. Avisos municipais a partir do painel CCOM

1. Crie uma chave no GitHub, em **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**:
   - em *Resource owner*, escolha a **organização da app** (se lá não aparecer, autorize os *fine-grained tokens* em **Settings → Personal access tokens** da organização);
   - em *Repository access*, escolha **Only select repositories** e só o repositório da app;
   - em *Permissions*, escolha **Contents: Read and write**;
   - em *Expiration*, escolha até 1 ano.
2. No `config.js` do **painel**, preencha `app.repo` com `<organização da app>/<organização da app>.github.io` e `app.nome` com o nome da app.
3. No painel, o botão com o nome da app, no menu **Gestão**, pede a chave da primeira vez e guarda-a só nesse navegador. Os avisos publicados aparecem na app cerca de um minuto depois.

Para a previsão do painel aparecer também na app: no `Codigo.gs` do servidor preencha `appRepo`, ponha a chave na propriedade `GH_TOKEN_APP` e execute `instalarPrevisaoApp`.

## 6. Divulgar

Partilhe o endereço da app. No Android a instalação faz-se no Chrome, em **Instalar aplicação**. No iPhone faz-se no Safari, em **Partilhar → Adicionar ao ecrã principal**. Para um código QR, pode usar qualquer gerador de QR com o endereço da app.

## 7. Receber as melhorias

Na sua cópia carregue em **Sync fork → Update branch**. Os ficheiros do município (`config.js`, `manifest.webmanifest`, `ulpc.json`, `bombeiros.json`, `avisos.json` e o logótipo) não são tocados pelo modelo.
