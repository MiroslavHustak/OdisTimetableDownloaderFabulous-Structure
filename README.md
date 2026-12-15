**Bulk downloader of ODIS timetables, Android 11+**

Read this first:
https://github.com/MiroslavHustak/LicenceConditionsAndOSSLicences

************************************************************

**The actual solution structure, revealing unidirectional F# project dependencies (as GitHub distorts the reality by displaying only an alphabetical order), is shown in the chart below. Top to bottom = compile order; a file can only use files above it:**

```
EmbeddedTP/
├── EmbeddedTP.fsproj
├── EmbeddedTP.fs
└── KODISJson/
    ├── kodisMHDTotal.json
    └── kodisMHDTotal2_0.json
```
```
OdisTimetableDownloaderMAUI (Solution)
├── OdisTimetableDownloaderMAUI.fsproj
├── obj/.../GeneratedLicenseKey.fs        (generated at build, compiled first)
├── AssemblyInfo/
│   └── AssemblyInfo.fs
├── NativeCode/
│   └── NativeCode.fs
├── Core/
│   ├── TDD.fs
│   ├── ErrorTypes.fs
│   ├── Types.fs
│   └── IsomorphismAndCardinality.fs
├── Settings/
│   ├── Messages.fs
│   ├── SettingsGeneral.fs
│   ├── SettingsDPO.fs
│   ├── SettingsKODIS.fs
│   └── SettingsMDPO.fs
├── ApplicativeFunctors/
│   └── Applicatives.fs
├── CEBuilders/
│   └── CEBuilders.fs
├── Extensions/
│   ├── ResultExtensions.fs
│   └── OptionExtensions.fs
├── Helpers/
│   ├── IO_Monad_Experiments/
│   │   └── IO_Monad.fs
│   ├── Helpers.fs
│   ├── Serialization.fs
│   └── Parsers.fs
├── ProgressTrackers/
│   └── ProgressTrackers.fs
├── DotNetInteroperabilityCode/
│   └── DotNetInteroperabilityCode.fs
├── JavaInteroperabilityCode/
│   ├── RealInternetChecker.fs
│   └── SSL_TLS_handling.fs
├── Libraries/
│   ├── CopyOrMoveDir.fs
│   └── ListParallel.fs
├── Monads/
│   ├── FreeMonads/
│   │   ├── CmdLineWorkflows.fs
│   │   └── FreeMonad.fs
│   └── StateMonads/
│       └── StateMonad.fs
├── Secrets/
│   ├── ApiKeys.fs
│   └── Secrets.json
├── Logging/
│   ├── DataModelling/
│   │   ├── DataModels.fs
│   │   ├── DataTransferModels.fs
│   │   └── TransformationLayers.fs
│   ├── LogEntries.fs
│   └── Logging.fs
├── Connectivity/
│   └── Connectivity.fs
├── ExceptionHandling/
│   └── ExceptionHandlers.fs
├── Domain/
│   ├── AndroidSpecificCodeDomain/
│   │   └── DataModelling/
│   │       ├── DataModels.fs
│   │       ├── DataTransferModels.fs
│   │       └── TransformationLayers.fs
│   └── DataManipulation/
│       ├── DataModellingApi/
│       │   ├── DataModels.fs
│       │   ├── DataTransferModels.fs
│       │   └── TransformationLayers.fs
│       ├── DataModelling/
│       │   └── DataModels.fs
│       └── PureFunctions/
│           └── ParseRecordData.fs
├── Infrastructure/
│   ├── AndroidSpecificCodeBL/
│   │   ├── TlsTrust.fs
│   │   ├── AndroidClientActivation.fs
│   │   └── AndroidMediaStore.fs
│   └── ImpureFunctions/
│       ├── IO_Operations/
│       │   ├── PureHelpers/
│       │   │   └── CreatePathsAndNames.fs
│       │   └── ImpureFunctions/
│       │       └── IO_Operations.fs
│       ├── DownloadSlotManager.fs
│       ├── JsonDataParser.fs
│       ├── RestApiLinks.fs
│       └── TimetableLinksParser.fs
├── BusinessLogic/
│   ├── KodisJsonTP/
│   │   ├── KODIS_BL_Record_R_Json.fs
│   │   └── KODIS_BL_Record_R.fs
│   ├── KodisCanopy/
│   │   ├── KODIS_BL_Record4_R_Json.fs
│   │   └── KODIS_BL_Record4_R.fs
│   ├── Dpo/
│   │   └── DPO_BL_R.fs
│   ├── Mdpo/
│   │   ├── MDPO_BL_R_Json.fs
│   │   └── MDPO_BL_R.fs
│   └── TP_Canopy_Difference_R.fs
├── Workflows/
│   ├── DPO_R.fs
│   ├── MDPO_R.fs
│   ├── KodisCanopy/
│   │   └── KODIS_Record4_R.fs
│   └── KodisJsonTP/
│       └── KODIS_Record_R.fs
├── XElmishUI/
│   ├── Infrastructure/
│   │   ├── AndroidSpecificCode/
│   │   │   ├── Diagnostics.fs
│   │   │   ├── AndroidSpecificCode.fs
│   │   │   ├── AndroidStorageBridge.fs
│   │   │   └── AndroidSAF.fs
│   │   ├── FileManagerLauncher.fs
│   │   ├── ComparisonResultFileLauncher.fs
│   │   ├── HardRestart.fs
│   │   ├── Counters.fs
│   │   └── ActorModels.fs
│   ├── ViewHelpers/
│   │   ├── ScreenHelpers.fs
│   │   └── ProgressWidgets.fs
│   ├── Commands/
│   │   ├── Upload.fs
│   │   ├── KodisTP.fs
│   │   ├── KodisCanopy.fs
│   │   ├── Dpo.fs
│   │   └── Mdpo.fs
│   └── App_New_UX.fs
├── MauiProgram.fs
├── Platforms/                            (conditional items compiled after MauiProgram.fs)
│   ├── Android/
│   │   ├── Assets/
│   │   ├── Resources/
│   │   │   ├── drawable/
│   │   │   │   └── ic_download.xml
│   │   │   ├── values/
│   │   │   │   └── colors.xml
│   │   │   └── xml/
│   │   │       ├── file_paths.xml
│   │   │       └── network_security_config.xml
│   │   ├── AndroidManifest.xml
│   │   ├── MainApplication.fs
│   │   └── MainActivity.fs
│   └── Windows/
│       ├── app.manifest
│       ├── App.fs
│       └── Main.fs
├── Resources/
│   ├── Fonts/
│   ├── Images/
│   ├── AppIcon/
│   │   ├── appicon.png
│   │   └── appiconfg.png
│   ├── Splash/
│   │   └── splash.svg
│   └── Raw/
├── logs/
├── EmbeddedTP/                           (separate project reference)
│   └── ...
└── Tests/                                (not part of the main fsproj)
    ├── Data/...
    ├── TestedCode/...
    ├── PropertyBasedTesting.fs
    └── Program.fs
```
