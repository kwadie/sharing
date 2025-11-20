## Setup

### Run the script

```shell

export PROJECT_ID="YOUR_PROJECT"

# the user that will run the hands-on-lab [format: user@domain.com]
export USER="user@domain.com"
export LOCATION="us-central1"

gcloud config set project $PROJECT_ID

gcloud services enable --project=$PROJECT_ID \
    bigquery.googleapis.com \
    bigquerydatapolicy.googleapis.com \
    biglake.googleapis.com \
    storage.googleapis.com \
    cloudresourcemanager.googleapis.com \
    dataproc.googleapis.com \
    compute.googleapis.com \
    orgpolicy.googleapis.com \
    aiplatform.googleapis.com

# Retrieve the Project Number from the $PROJECT_ID
export PROJECT_NUMBER=`gcloud projects describe $PROJECT_ID \
 --format="value(projectNumber)"`

# This command gets your currently active gcloud email and formats it
export USER_EMAIL="user:${USER}"

# This list contains all the required roles
ROLES_TO_ADD=(
    "roles/compute.admin"
    "roles/bigquery.admin"
    "roles/storage.admin"
    "roles/serviceusage.serviceUsageAdmin"
    "roles/dataproc.admin"
    "roles/aiplatform.colabEnterpriseAdmin"
    "roles/aiplatform.user"
)

# Loop through the array and add each role
for ROLE in "${ROLES_TO_ADD[@]}"; do
  echo "Adding $ROLE to $MEMBER_EMAIL..."
  gcloud projects add-iam-policy-binding $PROJECT_ID \
      --member=$USER_EMAIL \
      --role=$ROLE \
      --condition=None
done

echo "All roles successfully added to $USER_EMAIL."

export COMPUTE_SA="serviceAccount:$PROJECT_NUMBER-compute@developer.gserviceaccount.com"

# This list contains all the required roles
ROLES_TO_ADD=(
    "roles/dataproc.worker"
    "roles/bigquery.connectionAdmin"
    "roles/bigquery.dataEditor"
    "roles/bigquery.jobUser"
    "roles/bigquery.admin"
    "roles/serviceusage.serviceUsageAdmin"
)

# Loop through the array and add each role
for ROLE in "${ROLES_TO_ADD[@]}"; do
  echo "Adding $ROLE to $COMPUTE_SA..."
  gcloud projects add-iam-policy-binding $PROJECT_ID \
      --member=$COMPUTE_SA \
      --role=$ROLE \
      --condition=None
done

echo "All roles successfully added to $COMPUTE_SA."

# Shielded VMs (constraints/compute.requireShieldedVm)
cat > shieldedVm.yaml << ENDOFFILE
name: projects/$PROJECT_NUMBER/policies/compute.requireShieldedVm
spec:
  rules:
  - enforce: false
ENDOFFILE
gcloud org-policies set-policy --project=$PROJECT_ID shieldedVm.yaml

# Require OS Login (constraints/compute.requireOsLogin)
cat > os_login.yaml << ENDOFFILE
name: projects/$PROJECT_NUMBER/policies/compute.requireOsLogin
spec:
  rules:
  - enforce: false
ENDOFFILE
gcloud org-policies set-policy --project=$PROJECT_ID os_login.yaml

export NETWORK_NAME=olake-hol-net
export SUBNET_ID=olake-hol-net
export SUBNET_RANGES='10.1.0.0/24'

gcloud compute networks --project=$PROJECT_ID create $NETWORK_NAME \
    --subnet-mode=custom

gcloud compute networks subnets --project=$PROJECT_ID create $SUBNET_ID-$LOCATION \
    --network=$NETWORK_NAME \
    --region=$LOCATION \
    --range=$SUBNET_RANGES
gcloud compute networks subnets --project=$PROJECT_ID update $SUBNET_ID-$LOCATION \
    --region=$LOCATION \
    --enable-private-ip-google-access

gcloud compute firewall-rules --project=$PROJECT_ID create allow-internal-ingress \
    --network=$NETWORK_NAME \
    --source-ranges=$SUBNET_RANGES \
    --destination-ranges=$SUBNET_RANGES \
    --direction=ingress \
    --action=allow \
    --rules=all
```

### Manually create a Runtime Template in the console 

(gcloud and REST API currently don’t allow setting the Python Version)

* In the cloud console, go to Colab Enterprise > Runtime templates > Create new runtime template
* Under "Runtime basics", use "biglake-demo-runtime-template"
* Under "Environment", select Python 3.11
* Under "Networking and security", select the network and subnetwork created by the script (olake-hol-net and olake-hol-net-<LOCATION>)

### Create a Colab Runtime

```shell
gcloud colab runtimes create --project=$PROJECT_ID \
    --region=$LOCATION \
    --display-name=biglake-demo-runtime \
    --runtime-template=biglake-demo-runtime-template \
    --runtime-user=${USER}
```

### Upload the notebook to BigQuery

* In the cloud console, go to BigQuery > Notebooks > Upload to notebooks
* Once the notebook is open, connect the runtime created in the previous step