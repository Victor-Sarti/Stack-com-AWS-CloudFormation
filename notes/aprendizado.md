 O AWS CloudFormation, uma Stack é um conjunto de recursos AWS criados e gerenciados a partir de um único template YAML ou JSON.

Ou seja, ao invés de criar manualmente cada recurso no console da AWS, você define tudo em código e o CloudFormation provisiona automaticamente a infraestrutura.

Exemplo:
Uma única Stack pode criar:

uma instância Amazon EC2;
um Security Group;
uma VPC;
buckets S3;
bancos de dados.

Todos esses recursos ficam organizados e vinculados à mesma Stack.

Vantagens da Stack
Automação da infraestrutura
Padronização de ambientes
Facilidade para recriar recursos
Controle e versionamento da infraestrutura
Remoção automática dos recursos ao excluir a Stack

ERROS:

O YAML é muito sensível à identação. - Um espaço errado já pode impedir a criação da Stack.

Caso o nome da chave SSH esteja errado - O CloudFormation não consegue criar a instância EC2.

PEQUENOS ERROS EM INFRAESTRUTURA COMO CODIGO, PODE IMPACTAR TODO O AMBIENTE!!

