# AWS DVA-C02 Prep — Fichas de estudio por servicio

Español · [English](README.en.md)

Una colección de **fichas de estudio para el examen AWS Certified Developer – Associate (DVA-C02)**. Cada archivo es una página HTML independiente que resume un servicio de AWS (o un grupo de servicios relacionados) con los conceptos clave que suelen salir en el examen, y termina con **5 preguntas de práctica** para comprobar lo aprendido.

## Cómo usarlo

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
| **Cómputo** | [Lambda](lambda.html) · [EC2 + ALB](ec2-alb.html) · [ECS, ECR y Copilot](ecs-ecr.html) · [Elastic Beanstalk](elastic-beanstalk.html) |
| **Almacenamiento y bases de datos** | [S3](s3.html) · [DynamoDB](dynamodb.html) · [RDS y Aurora](rds-aurora.html) · [ElastiCache](elasticache.html) |
| **Integración y mensajería** | [SQS y SNS](sqs-sns.html) · [Kinesis](kinesis.html) · [EventBridge](eventbridge.html) · [Step Functions](step-functions.html) |
| **APIs y distribución de contenido** | [API Gateway](api-gateway.html) · [CloudFront](cloudfront.html) |
| **Seguridad** | [IAM](iam.html) · [Cognito](cognito.html) · [KMS y cifrado](kms-encryption.html) |
| **Despliegue e IaC** | [CloudFormation](cloudformation.html) · [SAM](sam.html) · [CDK](cdk.html) · [CI/CD](cicd.html) |
| **Monitorización** | [CloudWatch](cloudwatch.html) |

## Estructura de cada ficha

- **Resumen** del servicio: qué es, cómo funciona y los detalles que importan para el examen (límites, configuración, integraciones, trampas típicas).
- **5 preguntas** estilo examen al final de cada ficha.

## Contribuir

¿Has visto un error, algo desactualizado o quieres añadir un servicio? Los issues y pull requests son bienvenidos.

## Fuente y aviso

Estos resúmenes están basados en el PDF del curso **Ultimate AWS Certified Developer Associate** de **Stephane Maarek** en Udemy, donde se explica cada servicio en detalle. Son un resumen propio para repasar y no sustituyen al curso: si te sirven, te recomiendo hacerlo completo. Todo el mérito del contenido original es de su autor.

Estos apuntes son material de estudio personal. No están afiliados ni respaldados por Amazon Web Services, y no son preguntas oficiales del examen. Consulta siempre la [documentación oficial de AWS](https://docs.aws.amazon.com/) y la [guía del examen DVA-C02](https://aws.amazon.com/certification/certified-developer-associate/), ya que los servicios cambian con el tiempo.

¡Mucha suerte en el examen! 🚀
