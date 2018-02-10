### AWS

#### Primeros pasos
Luego de crear la cuenta se deben realizar los siguientes pasos para proteger la cuenta root y crear la cuenta secundaria

##### Activate MFA on your root account
* Pendiente por error con el MFA Virtual

##### Create individual IAM groups
* Se crea grupo Administrators con la política de "AdministratorAccess"

##### Create individual IAM users
* Se crea usuario perteneciente al grupo "Administrators"
* Se habilita las Access Keys y se descargan
* Se guarda el link para acceso por consola https://xxxxx.signin.aws.amazon.com/console

##### Configurar connexión
Abrir GitBash

	aws configure
	AWS Access Key ID [****************BRXQ]: XXXXX
    AWS Secret Access Key [****************QfSX]: XXXX
    Default region name [us-west-2]:
    Default output format [None]:
 
Para verificar se puede validar el siguiente comando

    aws iam list-users --output table
    ---------------------------------------------------------------
    |                          ListUsers                          |
    +-------------------------------------------------------------+
    ||                           Users                           ||
    |+------------+----------------------------------------------+|
    ||  Arn       |  arn:aws:iam::XXXXX:user/XXXX                ||
    ||  CreateDate|  2018-02-10T00:43:11Z                        ||
    ||  Path      |  /                                           ||
    ||  UserId    |  AIDAJ32DS2W7Q4LBJTKW2                       ||
    ||  UserName  |  XXXXX                                       ||
    |+------------+----------------------------------------------+|

Verificar conexión usando un Script de Python

    # py iam-get-users.py
    {'Users': [{'Path': '/', 'UserName': 'xxxx', 'UserId': 'xxxx', 'Arn':
    'arn:aws:iam::xxxx:user/xxxx', 'CreateDate': datetime.datetime
    (2018, 2, 10, 0, 43, 11, tzinfo=tzutc())}], 'IsTruncated': False,
    'ResponseMetadata': {'RequestId': '4d9cae2b-0e01-11e8-a8d8-xxxx',
    'HTTPStatusCode': 200, 'HTTPHeaders': {'x-amzn-requestid':
    '4d9cae2b-0e01-11e8-a8d8-xxxx', 'content-type': 'text/xml', 
    'content-length': '557', 'date': 'Sat, 10 Feb 2018 01:25:38 GMT'},
    'RetryAttempts': 0}}

##### Listado Scripts
###### [crear.sh](https://github.com/fpelaezt/devops/blob/master/aws-scripts-cli/crear.sh)
