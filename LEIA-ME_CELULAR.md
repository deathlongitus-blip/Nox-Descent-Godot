# Como gerar o APK do Nox Descent só com o celular

Você vai usar o GitHub (grátis) para compilar o app na nuvem. Leva uns 20 a 30 minutos na primeira vez. Dica: no Chrome do celular, abra o menu (3 pontinhos) e marque **"Versão para computador"**. O site do GitHub fica bem mais fácil de usar.

## Parte 1: criar a conta e o repositório
1. Entre em github.com e crie uma conta (Sign up).
2. Toque em **+** (canto superior) > **New repository**.
3. Nome: `nox-descent`. Marque **Private** (só você vê). Marque **Add a README file**. Toque em **Create repository**.

## Parte 2: criar o arquivo de automação
1. No repositório, toque em **Add file** > **Create new file**.
2. No campo do nome, digite exatamente: `.github/workflows/android.yml` (as barras criam as pastas sozinhas).
3. Abra o arquivo `android.yml` que enviei, copie TODO o texto e cole no grande campo de texto.
4. Toque em **Commit changes** > **Commit changes** de novo.
(O primeiro build vai falhar ou pular, porque ainda não tem o jogo. É normal.)

## Parte 3: enviar o jogo
1. Toque em **Add file** > **Upload files**.
2. Escolha o arquivo `jogo.zip` que enviei (não precisa descompactar). Espere carregar (15 MB).
3. Toque em **Commit changes**.

## Parte 4: esperar e baixar
1. Toque na aba **Actions**. Aparece "Compilar APK" rodando (bolinha amarela). Espere uns 10 a 25 minutos até ficar com um check verde.
2. Volte à página inicial do repositório. Do lado direito (ou mais abaixo no celular) toque em **Releases** > **Nox Descent (APK)**.
3. Em Assets, toque em **nox-descent.apk** para baixar.
4. Abra o arquivo baixado. O Android vai pedir para permitir instalar apps desse navegador ("Fontes desconhecidas"): permita e instale.

## Se der erro
- Se a bolinha ficar **vermelha**: toque na execução, depois em **apk**, abra o passo que está com X vermelho, copie as últimas ~40 linhas e me mande. Eu corrijo e você envia o `jogo.zip` novo.
- Para enviar uma versão nova: **Add file** > **Upload files** com um `jogo.zip` novo (mesmo nome). Ele substitui o anterior e o build roda de novo sozinho.
- A release `latest` é substituída a cada build.

## O que esperar
- É um APK de teste (assinado com chave de depuração). Funciona para jogar e testar.
- Os controles de toque são os botões que já estão no jogo. O botão "voltar" do Android funciona como Esc.
- Eu nunca testei esse build de verdade. É normal precisar de 1 a 3 rodadas de correção.
