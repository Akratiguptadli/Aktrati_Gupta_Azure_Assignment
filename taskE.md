{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "f1ff9385-5bd5-499e-91e1-5272d00c3377",
   "metadata": {},
   "outputs": [],
   "source": [
    "## Reflection Memo – SmartGear Retail Assignment\n",
    "\n",
    "### 1. Biggest Surprise About Azure Tooling\n",
    "I was surprised by how seamlessly Azure services like Storage, Data Factory, Databricks,and Synapse integrate with each other.\n",
    "The ability to move data across services with minimal configuration made the workflow feel powerful and scalable.\n",
    "\n",
    "### 2. A Challenge You Hit and the Fix\n",
    "Firstly creating blob storage was not working for me at all . I tried many times but it didn't then i tried creating data lake storage\n",
    "    which worked for me through powershell so i completed first task through powershell .\n",
    "    \n",
    "    In task B i faced challenges for running python file after creating Databricks . i created multiple times but failed due to qouta then \n",
    "i gone through pay as u go which worked for me well .\n",
    "\n",
    "    In task C i created synapse workspace and did serverless SQL script too but during trigger i faced challenges and\n",
    "then figured out the issue was in file name and fixed it after which script run .\n",
    "     I struggled with setting a dynamic filename in the sink dataset. \n",
    "Initially, I tried embedding the date directly in the dataset path, which caused a schema import error.\n",
    "I fixed it by parameterizing the dataset and passing the filename from the pipeline using dynamic content — a valuable lesson in how ADF handles paths.\n",
    "\n",
    "### 3. Data Factory vs. Databricks – When to Use What\n",
    "Databricks is ideal for data transformation and analysis, like aggregating sales by region in Task B.\n",
    "Data Factory, on the other hand, excels at orchestrating data movement, as seen in Task D’s nightly copy pipeline. \n",
    "I’d use Databricks for logic-heavy ETL and ADF for scheduling and automation."
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python ipykernel",
   "language": "python",
   "name": "myenv"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.12.7"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
