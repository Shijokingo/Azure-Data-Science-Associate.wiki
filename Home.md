Welcome to the Azure-Data-Science-Associate wiki!

Explore the Python SDK

https://learn.microsoft.com/en-us/training/modules/explore-developer-tools-for-workspace-interaction/3-explore-python-sdk

Install the Python SDK
To install the Python SDK within your Python environment, you need Python 3.7 or later. You can install the package with pip:

pip install azure-ai-ml

Connect to the workspace
After the Python SDK is installed, you'll need to connect to the workspace. By connecting, you're authenticating your environment to interact with the workspace to create and manage assets and resources.

To authenticate, you need the values to three necessary parameters:

subscription_id: Your subscription ID.
resource_group: The name of your resource group.
workspace_name: The name of your workspace.

Next, you can define the authentication by using the following code:

from azure.ai.ml import MLClient
from azure.identity import DefaultAzureCredential

ml_client = MLClient(
    DefaultAzureCredential(), subscription_id, resource_group, workspace
)

After defining the authentication, you need to call MLClient for the environment to connect to the workspace. You'll call MLClient anytime you want to create or update an asset or resource in the workspace.

For example, you'll connect to the workspace when you create a new job to train a model:

from azure.ai.ml import command

# configure job

job = command(
    code="./src",
    command="python train.py",
    environment="AzureML-sklearn-0.24-ubuntu18.04-py37-cpu@latest",
    compute="aml-cluster",
    experiment_name="train-model"
)

# connect to workspace and submit job
returned_job = ml_client.create_or_update(job)



View the exercise repo at https://microsoftlearning.github.io/mslearn-azure-ml/.

