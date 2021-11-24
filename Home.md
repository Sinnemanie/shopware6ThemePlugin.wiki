# Welcome to the shopware6ThemePlugin wiki!

## Twig

### Check if User/Customer is logged in

Twig Template:

`{{ context.customer is not null and not context.customer.guest ? 1 : 0 }}`

***
