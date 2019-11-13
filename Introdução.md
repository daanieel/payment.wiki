Este pacote permite gerenciar cobranças de transações.

# Instalação

### Primeiro passo
Comece instalando a biblioteca utilizando o comando

`composer require octo/payment`

### Segundo passo
Adicione o ServiceProvider ao array de providers no arquivo `config/app.php`

`Octo\Payment\ServiceProvider::class,`

### Terceiro passo
configurar as variáveis de ambiente no seu arquivo `.env` as variáveis

`PAYMENT_TABLE_PREFIX=`

Voce pode adicionar um prefixo as tabelas que serão criadas no banco de dados. Não esqueça de adicionar um separador como no exemplo: `pay_` `payment.`