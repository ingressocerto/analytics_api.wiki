**INGRESSO CERTO**
# ANALYTICS API

Esta documentação tem a finalidade de auxiliar e ensinar como consumir as APIs de integração do Ingresso Certo Analytics.

Todas as APIs devem ser acessadas a partir da URL base `{base_url}` a seguir:

```
https://analytics.ingressocerto.com/api/v1
```

Para começar a usar a API de integração do Ingresso Certo Analytics, é necessário solicitar o cadastro do usuário e senha vinculados à marca dos eventos que deseja obter os dados.

As requisições devem ser feitas usando "basic authentication", ou passando o parâmetro "token" via GET ou POST.

#### BASIC AUTH EXAMPLE

```php
<?php

$curl = curl_init('http://{base_url}/{api_name}');

curl_setopt($curl, CURLOPT_USERPWD, 'username:password');
curl_setopt($curl, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);

?>
```

#### TOKEN EXAMPLE

```php
<?php

$curl = curl_init('http://{base_url}/{api_name}?token={access_token}');

?>
```

#### ENDPOINTS 

[API Product](product)

[API Sku](sku)

[API Ticket](ticket)