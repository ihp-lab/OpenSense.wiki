# Pipeline Editor

You can use Pipeline Editor to edit pipelines by selecting components and connecting them together.

To add a component, click `Add` button on the left. Then select and add a component you want to instantiate.

Components may have inputs and output ports. To connect two ports, the transmitted data type of the input port and the output port should be matched.
To connect an instance's input port, select that instance, click `Add` button in the middle, and select an input port that is not assigned an output port.
Then all currently available output ports with matched data type will be listed.
Select one of them to connect the input and the output.
Some components do not need all their inputs have a connection.

To change the settings of an instance, click the instance. Its settings will be shown on the right of the window if available.

Pipelines can be saved or loaded. There are some sample configurations provided in the OpenSense repository. You may want to load them and have a try, but remember to change environment related settings, such as the webcam you want to use.

# Pipeline Executer

Pipeline Executer can execute a saved pipeline.

You first open a pipeline configuration, then run the pipeline.

Multiple executers can be opened at the same time. However, if you run multiple pipelines requiring a same system resource, such as a AzureKinect sensor, only 1 pipeline can run correctly.

## Known Issues

In some rare cases, the layout of component status controls may be overlapped with each other. You can move up or down the overlapped component to change the automatically generated layout.

`Local Exporter` will not release the port after the pipeline is stopped. You have to restart OpenSense application.

Only 1 OpenPose instance is supported at the same time.

# Gaze Calibrator

Gaze Calibrator is a wizard of creating models for gaze to display coordinate converter.
With this tool, you first setup your camera, then collect training data points, then train and save a model.
The trained model file can be referenced by `OpenSense.Components.GazeToDisplay` component.

# OpenSmile Converter

openSMILE have some built-in components. Normally, it uses its own configuration files to create openSMILE pipelines. These configuration files are text files using a unique syntax.

OpenSmile Converter can convert selected openSMILE configuration to a OpenSense compatible format.

The converted configuration will be saved separately into a folder next to the configuration you selected.
If the component includes other shared configuration files, these files will also be converted.

This conversion is done by altering all wave source components to `RawWaveSource` component and altering all sink components to `RawDataSink` component. The name of such instances remains unchanged. These two components are added to our customized build of openSMILE and they can help connecting an openSMILE pipeline with an OpenSence pipeline.

The `RawWaveSource` component have some configuration fields, such as sample rate and number of channels. You need to match it with data format coming from OpenSense.

## Known Issues

Some complex configurations may not be converted successfully.
