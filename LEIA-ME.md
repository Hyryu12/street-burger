# Food Truck — Controle

Duas ferramentas: o fechamento diário (para sua mãe) e o custo por produto (para você).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | Fechamento do dia e resumo do mês |
| `custos.html` | Insumos, ficha técnica, margem e ponto de equilíbrio |
| `manifest.json` | Faz o site virar app instalável |
| `sw.js` | Service worker — funciona sem internet |
| `icone-*.png` | Ícones da tela de início |

Publique a **pasta inteira**. Se faltar o `manifest.json` ou o `sw.js`, o app ainda funciona, mas perde a instalação e o modo offline.

## Publicar — opção rápida (Netlify, 3 minutos)

1. Abra `app.netlify.com/drop`
2. Arraste a pasta `food-truck` inteira para a área indicada
3. Copie o endereço gerado (algo como `nome-aleatorio.netlify.app`)
4. Em *Site configuration → Change site name*, troque para algo memorável

Não precisa criar conta para o deploy inicial, mas crie uma para não perder o site.

## Publicar — opção estável (GitHub Pages, 10 minutos)

1. Crie um repositório novo em github.com (pode ser público)
2. *Add file → Upload files* e envie todos os arquivos da pasta
3. *Settings → Pages → Source: Deploy from a branch → main / (root)*
4. Aguarde uns dois minutos; o endereço aparece na própria tela

## Instalar no celular

**Android (Chrome):** abra o endereço → menu ⋮ → *Instalar aplicativo*

**iPhone (Safari, precisa ser o Safari):** abra o endereço → botão de compartilhar → *Adicionar à Tela de Início*

Depois de instalado, abre em tela cheia, sem barra de navegador, e funciona sem sinal — o que importa dentro do truck.

## Como os dados são guardados

Ficam no armazenamento do próprio navegador (`localStorage`), no aparelho. Isso significa:

- **Não sincroniza entre aparelhos.** O celular da sua mãe e o seu têm dados separados.
- **Apagar dados de navegação apaga tudo.** É o único jeito real de perder.
- **Nada sai do aparelho.** Não há servidor nem conta.

Por isso o backup existe. **Faça um por mês:** *Ver o mês → Baixar backup* gera um `.json` com os lançamentos diários e a ficha técnica juntos. Guarde no e-mail ou no Drive. Para restaurar num aparelho novo, use *Restaurar backup* no mesmo lugar.

Se você quiser sincronizar entre os dois celulares depois, o caminho é trocar essa camada por um banco em nuvem. Vale a pena só quando a rotina já estiver rodando.

## Rotina sugerida

**Todo dia, sua mãe:** lança o fechamento e aperta *Salvar o dia*. Menos de um minuto.

**Toda semana, você:** confere o resumo e ajusta o que estiver estranho.

**Todo mês, você:** baixa o backup, revisa os preços dos insumos em `custos.html` (preço de carne e pão muda o tempo todo) e olha o ponto de equilíbrio.

**A cada trimestre:** uma semana de contagem — sete dias anotando tudo por tipo de item, inclusive bebida e porção. É o que atualiza o mix de vendas.

## Detalhes que mudam o resultado

- No campo **Apps**, lance o valor cheio que o cliente pagou, não o repasse. A comissão entra como gasto do dia.
- **Retirada pessoal** é o campo mais importante. É o que separa a empresa da casa.
- Em `custos.html`, cadastre **embalagem e descartável como insumo**. É o custo que todo mundo esquece.
- O **pró-labore** dos seus pais entra nas contas fixas. Salário não é lucro.
