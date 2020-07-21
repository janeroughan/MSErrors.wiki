Welcome to the Python Errors wiki!

AttributeError: 'NoneType' object has no attribute 'id'\n"]

Lab 6A and 6B DP100

from azureml.pipeline.core.run import PipelineRun
from azureml.widgets import RunDetails

published_pipeline_run = PipelineRun(ws.experiments[experiment_name], run_id)
RunDetails(published_pipeline_run).show()

from azureml.pipeline.core.run import PipelineRun
from azureml.widgets import RunDetails

published_pipeline_run = PipelineRun(ws.experiments[experiment_name], run_id)
x = RunDetails(published_pipeline_run).show()