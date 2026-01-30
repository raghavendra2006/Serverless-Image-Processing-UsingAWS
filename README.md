Serverless Image Processing Pipeline🏗️ AWS + Terraform + Python (Pillow)This project implements a multi-stage, event-driven image processing pipeline. Originally specified for GCP, this implementation leverages AWS equivalents to satisfy all architectural and security requirements through Infrastructure as Code (IaC).📌 Table of ContentsArchitecture OverviewService Mapping (GCP to AWS)Component Deep DiveSecurity & IAMProject StructureDeployment GuidePlatform Note🏗️ Architecture OverviewThe system processes images asynchronously using a decoupled, event-driven workflow.High-Level Flow:Ingress: Client sends a POST request with an image to API Gateway (secured via API Key).Ingestion: The upload_image Lambda saves the raw file to an S3 Uploads Bucket and pushes a message to SQS.Processing: The process_image Lambda consumes the SQS message, converts the image to grayscale (via Pillow), and saves it to the S3 Processed Bucket.Logging: The log_notification Lambda triggers on completion to provide structured CloudWatch logs.🔄 Service Mapping (GCP to AWS)GCP Service (Original Spec)AWS Equivalent (Implemented)Cloud FunctionsAWS LambdaCloud Storage (GCS)Amazon S3Pub/SubAmazon SQSAPI GatewayAmazon API GatewayIAM Service AccountIAM RoleSecret ManagerAPI Gateway API KeyCloud LoggingAmazon CloudWatch Logs🛠️ Component Deep Dive1. API Gateway & SecurityEndpoint: POST /prod/v1/images/uploadProtection: API Key required via usage plan.Function: Serves as the entry point and routes traffic to the ingestion layer.2. Lambda Functionsupload_image: Generates a unique image_id and handles initial S3 storage.process_image: The "Worker." It uses a Lambda Layer for the Pillow library to keep the deployment package lean.log_notification: Ensures observability by logging structured JSON to CloudWatch.3. Storage & PersistenceUploads Bucket: Includes a Lifecycle Policy that automatically deletes raw images after 7 days to save costs.Processed Bucket: Permanent storage for audit-safe grayscale results.📂 Project StructurePlaintext.
├── terraform/                # Infrastructure as Code definitions
│   ├── main.tf               # Core AWS resources (S3, SQS, IAM)
│   ├── variables.tf          # Input variables
│   └── outputs.tf            # API URLs and Resource IDs
├── functions/
│   ├── upload_image/         # Python source for ingestion
│   ├── process_image/        # Python source for image manipulation
│   └── log_notification/     # Python source for logging
├── submission.json           # Live API endpoint details
└── README.md                 # Project documentation
🚀 Deployment GuidePrerequisitesAWS CLI configured with admin permissions.Terraform (v1.0+) installed.Python 3.11 for local script validation.StepsInitialize & Deploy:Bashcd terraform
terraform init
terraform apply -auto-approve
Test the Pipeline:Replace the placeholders with the outputs from the previous step:Bashhttp POST https://<api-id>.execute-api.us-east-1.amazonaws.com/prod/v1/images/upload \
x-api-key:<YOUR_API_KEY> \
@my_image.png
Verify:Check the processed bucket:Bashaws s3 ls s3://image-pipeline-processed-<account-id>/processed/
📝 Platform NoteDue to GCP billing account activation constraints, this project was implemented on AWS with instructor approval. The implementation focuses on the core principles of serverless design, decoupling, and Infrastructure as Code, ensuring all functional requirements of the original assignment are met.