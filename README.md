# AWS DVA-C02 Prep — Fichas de estudio por servicio

Español · [English](README.en.md)

Una colección de **fichas de estudio para el examen AWS Certified Developer – Associate (DVA-C02)**. Cada archivo es una página HTML independiente que resume un servicio de AWS (o un grupo de servicios relacionados) con los conceptos clave que suelen salir en el examen, y termina con **5 preguntas de práctica** para comprobar lo aprendido.

## Cómo usarlo

**Online:** haz clic en cualquier ficha de la tabla de abajo y se abrirá directamente en el navegador.

**En local:**

1. Clona o descarga el repositorio:
   ```bash
   git clone https://github.com/husna4/aws-dva-study-cards.git
   ```
2. Abre cualquier archivo `.html` en tu navegador. No hace falta instalar nada, ni servidor, ni conexión a internet.
3. Lee el resumen y después responde las 5 preguntas del final.

Cada ficha tiene una barra de progreso para que sepas cuánto llevas estudiado; se guarda localmente en tu navegador (`localStorage`).

## Fichas

| Área | Ficha |
|---|---|
| **Cómputo** | [Lambda](https://husna4.github.io/aws-dva-study-cards/lambda.html) · [EC2 + ALB](https://husna4.github.io/aws-dva-study-cards/ec2-alb.html) · [ECS, ECR y Copilot](https://husna4.github.io/aws-dva-study-cards/ecs-ecr.html) · [Elastic Beanstalk](https://husna4.github.io/aws-dva-study-cards/elastic-beanstalk.html) |
| **Almacenamiento y bases de datos** | [S3](https://husna4.github.io/aws-dva-study-cards/s3.html) · [DynamoDB](https://husna4.github.io/aws-dva-study-cards/dynamodb.html) · [RDS y Aurora](https://husna4.github.io/aws-dva-study-cards/rds-aurora.html) · [ElastiCache](https://husna4.github.io/aws-dva-study-cards/elasticache.html) |
| **Integración y mensajería** | [SQS y SNS](https://husna4.github.io/aws-dva-study-cards/sqs-sns.html) · [Kinesis](https://husna4.github.io/aws-dva-study-cards/kinesis.html) · [EventBridge](https://husna4.github.io/aws-dva-study-cards/eventbridge.html) · [Step Functions](https://husna4.github.io/aws-dva-study-cards/step-functions.html) |
| **APIs y distribución de contenido** | [API Gateway](https://husna4.github.io/aws-dva-study-cards/api-gateway.html) · [CloudFront](https://husna4.github.io/aws-dva-study-cards/cloudfront.html) |
| **Seguridad** | [IAM](https://husna4.github.io/aws-dva-study-cards/iam.html) · [Cognito](https://husna4.github.io/aws-dva-study-cards/cognito.html) · [KMS y cifrado](https://husna4.github.io/aws-dva-study-cards/kms-encryption.html) |
| **Despliegue e IaC** | [CloudFormation](https://husna4.github.io/aws-dva-study-cards/cloudformation.html) · [SAM](https://husna4.github.io/aws-dva-study-cards/sam.html) · [CDK](https://husna4.github.io/aws-dva-study-cards/cdk.html) · [CI/CD](https://husna4.github.io/aws-dva-study-cards/cicd.html) |
| **Monitorización** | [CloudWatch](https://husna4.github.io/aws-dva-study-cards/cloudwatch.html) |

## Estructura de cada ficha

- **Resumen** del servicio: qué es, cómo funciona y los detalles que importan para el examen (límites, configuración, integraciones, trampas típicas).
- **5 preguntas** estilo examen al final de cada ficha.

## Contribuir

¿Has visto un error, algo desactualizado o quieres añadir un servicio? Los issues y pull requests son bienvenidos.

## Fuente y aviso

Estos resúmenes están basados en el PDF del curso **Ultimate AWS Certified Developer Associate** de **Stephane Maarek** en Udemy, donde se explica cada servicio en detalle. Son un resumen propio para repasar y no sustituyen al curso: si te sirven, te recomiendo hacerlo completo. Todo el mérito del contenido original es de su autor.

Estos apuntes son material de estudio personal. No están afiliados ni respaldados por Amazon Web Services, y no son preguntas oficiales del examen. Consulta siempre la [documentación oficial de AWS](https://docs.aws.amazon.com/) y la [guía del examen DVA-C02](https://aws.amazon.com/certification/certified-developer-associate/), ya que los servicios cambian con el tiempo.

¡Mucha suerte en el examen! 🚀
