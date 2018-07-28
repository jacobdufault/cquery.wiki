
cquery will automatically add these flags on windows: `-fms-extensions`, `-fms-compatibility`, and `-fdelayed-template-parsing`. This may cause issues if you are cross compiling; pass `-fno-ms-extensions`, `-fno-ms-compatibility`, and `-fno-delayed-template-parsing` to disable them. One way to do this is with the [[ Initialization Options ]]
