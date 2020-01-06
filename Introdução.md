Este pacote permite gerenciar cobranças de transações.

# Instalação

### Primeiro passo
Comece instalando a biblioteca utilizando o comando

`composer require daanieel/payment`

### Segundo passo
Adicione o ServiceProvider ao array de providers no arquivo `config/app.php`

`Octo\Payment\ServiceProvider::class,`

### Terceiro passo
configurar as variáveis de ambiente no seu arquivo `.env`

`PAYMENT_TABLE_PREFIX=`

Voce pode adicionar um prefixo as tabelas que serão criadas no banco de dados. Não esqueça de adicionar um separador como no exemplo: `pay_` `payment.`

### Configuração da Moeda
Lembrando que todo valor monetario é tratado com a bilioteca [Money PHP](http://moneyphp.org/)
A moeda padrão é o Real Brasileiro (BRL). Você pode alterar a moeda padrão configurando a variável de ambiente `PAYMENT_CURRENCY` :

`PAYMENT_CURRENCY=us`


Além de configurar a moeda, você também pode especificar um código de idioma a ser usado para formatar valores monetários para exibição. Internamente, utilizamos a classe [NumberFormatter](https://www.php.net/manual/en/class.numberformatter.php) do PHP para definir a localidade da moeda:

`PAYMENT_CURRENCY_LOCALE=pt_BR`

:warning: **Importante**: Para usar códigos de idioma diferentes, verifique se a extensão `ext-intl` do PHP está instalada e configurada no seu servidor!

### Quarto passo

**Copie a configuração do pacote para sua configuração local com o comando de publicação**

`php artisan vendor:publish --tag=config`

**Copie também os arquivos de style para os exemplos**

`php artisan vendor:publish --tag=public --force`

### Quinto passo
Certifique-se de ter configurado um banco de dados e use o comando :

`php artisan migrate`