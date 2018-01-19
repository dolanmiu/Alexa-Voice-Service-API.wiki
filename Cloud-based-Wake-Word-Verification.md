Need to use Snowboy to detect wake word first

In the `Recognize` Event, it must contain 500ms of pre-roll

AVS will handle the rest. AVS May send a `StopCapture` earlier if its detects a false positive (failed verification).

They recommend a Circular Buffer to store the mic stream