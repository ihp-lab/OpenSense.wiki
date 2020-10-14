# Pipeline Editor



# Pipeline Executer

Pipeline Executer can execute a saved pipeline.

You first open a pipeline configuration, then run the pipeline.

Multiple executers can be opened at the same time. However, if you run multiple pipelines requiring a same system resource, such as a AzureKinect sensor, only 1 pipeline can run correctly.

## Known Issues

In some rare cases, the layout of component status controls may be overlapped with each other. You can move up or down the overlapped component to change the automatically generated layout.

`Local Exporter` will not release the port after the pipeline is stopped. You have to restart OpenSense application.

# Gaze Calibrator



# OpenSmile Converter

It can convert selected openSMILE configuration to a OpenSense compatible format.

This is done by altering all wave source components to a `RawWaveSource` component and altering all sink components to a `RawDataSink` component. The name of such components remains unchanged. These two components can help connecting an openSMILE pipeline with an OpenSence pipeline. 

The `RawWaveSource` component have some configuration fields, such as sample rate and channel. You need to match it with data format coming from OpenSense.

## Known Issues

Some configurations may not be successfully converted.
