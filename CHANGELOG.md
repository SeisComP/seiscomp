# Change Log

All notable changes to SeisComP are documented here.

## 7.5.1

-   trunk
    -   Update MLc documentation.
    -   Fix wrong handling of parametric H and c6.
    -   Fix warning "socket read returned no data" with HTTP client.
-   scautoloc
    -   Fix segfault with --ep if a pick of an amplitude cannot be found.
-   scevent
    -   Improve event-id-sync
        -   A secondary instance now collects picks referenced through arrvivals
            and sends them along with event id requests to the main instance.
        -   A main instance now honors `eventAssociation.maximumMatchingArrivalTimeDiff`
            when matching origins against reserved and persisted eventIDs. Picks are then
            compared by network, station, phase and pick time, as for regular
            event association, instead of by pick publicID. This lets reservations
            match origins built from picks of another system, whose pick publicIDs
            never match.
-   fdsnws
    -   Support eduperson_entitlement in JWT.
-   fdsnxml2inv
    -   Use "count" with FDSNXML as recommended by FDSN.
-   GUI
    -   Fix description w.r.t. `eventlist.highlight`.
-   scconfig
    -   Fix crash.
-   scrttv
    -   Support stream regions crossing the dateline.

## 7.5.0

```SC_API_VERSION 17.5.0```

-   seedlink
    -   Change mseedfifo plugin `noexit` parameter default to true.
    -   Add location support to ewexport and ewexport_pasv plugin.
    -   Expose netto, netdly and keepalive as station parameters from
        chain_plugin.
-   slarchive
    -   Skip purging stations for keep < 0.
-   trunk
    -   Add Mwpd duration-amplitude moment magnitude plugin contributed
        by Mustafa Comoglu (GA).
    -   Fix some application config descriptions w.r.t. the available
        value set.
    -   Add SQLite3 database connection `busy_timeout` and `journal` URL
        parameters.
    -   Report homogeneous travel time table duplicate velocity definition.
    -   Add MYSQL/PostgreSQL database TLS connection support contributed
        by Mustafa Comoglu (GA).
    -   stdloc
        -   Add methodID and earthModelID to profile options.
        -   Make default methodID and earthModelID compatible with QuakeML
            by replacing colon with slash.
        -   Use the sum of the weighted residuals in the likelihood function.
        -   Compute GridSearch/OctTree covariance around the expected hypocenter.
        -   Use pick weights in the LeastSquares covariance matrix.
        -   Compute full hypocenter uncertainties with fixed depth for all methods.
        -   Compute confidence ellipsoid orientation as defined by QuakeML.
        -   Warn user when the computed uncertainty is not reliable. 
    -   Add `populateCIVersionAttributeTemplate` to configure a template
        pattern to generate the version attribute content.
-   fdsnws
    -   Fix event geographic, depth and event type filters.
    -   Support updatedafter in the event service.
    -   Export station magnitudes, amplitudes and all referenced magnitudes.
        -   New request parameter includestationmagnitudes (stationmagnitudes,
            stamags) adds the station magnitudes of the exported origins, the
            station magnitude contributions of the exported magnitudes, the
            referenced amplitudes and, with includearrivals, their picks. The new
            configuration parameter hideStationMagnitudes (default: true) has to
            be disabled to allow it.
    -   Event service version is 1.3.0.
-   GUI
    -   Add Equal Earth map projection contributed by Mustafa Comoglu (GA).
    -   Add `eventlist.filter.fx.enabled` option.
    -   Keep unassociated origins at the bottom of the event list and list
        unassociated origins in sort order.
-   scalert
    -   Add eventType filter.
-   scamp
    -   Add `--db-disable` cli flag to prevent online db usage.
    -   Fix reusing of amplitudes with different type in combination
        with offline processing and `--reprocess`.
-   scardac
    -   Improve performance by not parsing record samples.
    -   Fix multi-threading segfault.
-   scdispatch
    -   Collect non public object childs in one message when using ADD.
-   scimex
    -   Add `hosts.<sink>.condition` for evaluation mode/status/type
        filtering contributed by Mustafa Comoglu (GA).
-   scquery
    -   Allow to read queries from external files.
-   scqueryqc
    -   Consider QC parameter names with space.
    -   Read inventory according to --inventory-db when given on command line.
-   scxmldump
    -   Export also amplitudes which are only referenced through station
        magnitudes.
-   scproclat
    -   Fix writing of log files which was broken.
    -   Add the stream ID to the pick and amplitude lines written to stdout.
-   scolv
    -   Fix "New event added" desktop notification which hasn't been shown
        anymore in previous version.
    -   Show the time residuals of the arrivals in the picker. Toggle the
        display with Ctrl+R (disabled by default).
    -   Sort picker traces by the largest absolute residual of all phases,
        not only P.
    -   Fix adding two rows with the picker filter add button.
    -   Validate filters in settings panel while typing.
    -   Keep event name, comment and felt report on custom commits.
-   scmvx
    -   Fix indicating closed stations with multiple epochs.
    -   Fix showing names of filtered stations.

## 7.4.0

**Important**: Version 7.0 introduced a fix to the computation of ML* amplitudes
               in IASPEI mode. With prior versions, amplitudes computed using
               peak-to-trough in IASPEI mode were not divided by 2, which was
               not consistent with the non-IASPEI implementation and not in
               accordance with IASPEI recommendations.
               Without any further configuration changes, you will notice ML*
               magnitudes offset by about −0.3 (−log(2)). Furthermore the
               resulting SNR is halved. You will need to account
               for this in your calibration function and the `minSNR` setting.
               Unfortunately, this change was not clearly announced during the
               release of version 7.0, so we are using this release note to
               address it.

               Furthermore the LOCSAT code has been fixed to properly initialize
               variables and to correctly read travel-time tables. This change
               can lead to different locations when existing locations are
               relocated or when processing an identical pickset compared to
               older versions.

```SC_API_VERSION 17.4.0```

-   seiscomp
    -   Add support for AlmaLinux which maps to RHEL.
    -   Add support for Ubuntu 26.04.
-   trunk
    -   Fix LOCSAT variable initializations and clean up code to get
        reproducible results in different build environments.
    -   Fix reading of LOCSAT travel time tables potential segmentation fault
        when too many distance samples are provided.
    -   Rename configuration option `messaging.encoding` to `messaging.contentType`
        in accordance with the configuration description, e.g. presented in
        scconfig.
    -   Add missed files to SDK: timewindow.ipp, endianess.h
    -   Add option `populateCIVersionAttribute` to all applications to enable
        the population of the creationInfo.version attribute with the current
        SeisComP version. If enabled then all modules which support that
        option (most standard processing modules do) will respect that setting.
    -   Fix possible infinite loop with a messaging connection if the connection
        is terminated while reading messages.
    -   Populate `Amplitude.filterID` in MLc, ML and MLv if `preFilter` is set.
    -   Preserve polygon definition order when reading FEP and spatial vector
        directories.
    -   Separate minimum and maximum range values in description of configuration
        parameters by `..` instead of `:`.
    -   Remove duplicate cities from `@DATADIR@/cities.xml`.
    -   Travel-time interface homogeneous
        -   Allow configuration of any phase and constant velocity by new global
            configuration parameter `ttt.homogeneous.[profile].velocities` which
            overrides `ttt.homogeneous.[profile].P-velocity` and
            `ttt.homogeneous.[profile].S-velocity`.
        -   Normalize coordinates of global configuration parameter
            `ttt.homogeneous.[profile].origin` supporting coordinate values within any
            range.
        -   Return with error in case of configuration errors and report the error.
-   magnitudes
    -   Ms_20: Test and report obsolete bindings configuration parameters.
-   scmaster
    -   Fix possible segmentation fault when handling already
        disconnected sessions.
    -   Fix resource leak in combination with disconnected sessions.
-   GUI
    -   Fix creation of logging manager if a Qt application is being used
        in tty mode only. Otherwise memory consumption will grow without limits.
    -   Show event description "felt report" in EventList (deactivated by
        default). The new column name is "FeltReport".
    -   Make `eventedit.origin.customColumn.*` work in combination with custom
        scripts to evaluate origins. Thanks to Luca Scarabello (SED) for the fix.
    -   Fix compilation with more Qt 6.x versions.
    -   Add tooltip to all lables in EventSummary (the panel which can be
        opened with F8 in scolv).
    -   Add map tiles store `xyz` contributed by Mustafa Comoglu (GA) which allows
        to read tiles from OSM and other online sources.
    -   Fix EventList database reading with eventID filter set.
-   seedlink
    -   Add seedlink servers to address description.
    -   Fix socket reuse option in ewexport_pasv_plugin.
-   fdsnws
    -   Add `agencyIDPolicy` config parameter.
-   scdispatch
    -   Add final log about the number of messages sent.
-   scautopick
    -   Fix bug where scautopick fails to detect picks on historical data: the issue
        happened if the station was closed and if the bindings did not provide a fixed
        channel (detectStream contains 2 characters, so it relies on SeisComP to find
        the vertical component) and the sensor doesn't have a Z component.
    -   Update FX documentation.
-   scautoloc
    -   Internal code rework.
    -   Correct statement on output objects when processing XML files.
    -   Use default period of 1 for mb amplitudes if not set. Picks without mb period
        values will now be considered assuming a period of 1 instead of ignoring them.
        This update changes the behavior of scautoloc if more picks become available
        for processing.
    -   Add playback --timing option which should be used with `creationTime` for
        fidelity processing of picks created in real time.
    -   Process manual picks if `autoloc.useManualPicks = true` independent of
        `autoloc.useManualOrigins`.
    -   Consider configuration of global parameters `LOCSAT.usePickBackazimuth` and
        `LOCSAT.usePickSlowness`.
-   scmag
    -   Fix `--reprocess` silently dropping other amplitude types per pick. Thank to
        Mustafa Comoglu (GA) for the fix.
    -   Add configuration option `updateParent` which updates the
        modification time of an origin if a magnitude has been
        added or removed.
-   scevent
    -   Add remote event ID synchronization. This feature allows `scevent` to synchronize
        with another instance on an eventID for a given origin. That enabled two
        systems (redundant setup) to maintain the same set of eventIDs.
    -   Add `EvFeltReport` command.
-   scevtls
    -   Do not print delimiter after last value.
-   scxmldump
    -   Rename `--with-childs` to `--with-children`.
-   scdb
    -   Handle multiple root objects, e.g. `Inventory` and `EventParameters` in one file.
-   fdsnxml2inv
    -   Extend valid date ranges and set year >= 2500 to unset when converting to FDSN StationXML.
-   ql2sc
    -   Add description for `allowRemoval`.
    -   Add option `strictModificationTime` which if enabled will
        block adding / removing local childs. This requires `scmag`
        to be configured with `updateParent = true`.
    -   Print processing variables and resolve placeholders for publicIDs provided in
        `processing.[white|black]list.publicIDs`.
    -   Fix forwarding EvPrefMw journal. Thise fixes in particular an issue when
        an incoming revision has fixed an Mw magnitude but ql2sc just checked the
        timestamp when any magnitude has been set. As both operations use different
        journals, the timestamps were computed incorrectly and the local update was
        rejected.
    -   Only request a local magnitude type change if the remote revision includes
        a more recent journal to do so or if the local version does not have a
        journal regarding that operation yet.
    -   Add mode `syncJournals` to forward event journals from `quakelink` to the
        local system. As journals are more a semantically description of the actions
        applied this is more performant and reliable than synchronizing event attributes.
        If this mode is enabled then synchronizing event attributes and event preferred
        pointers should be disabled.
    -   Fix routing configuration.
    -   Add support for "felt report" description.
-   scconfig
    -   Fix deleting parameter structures when saving to file.
    -   Sort binding profiles in Bindings panel alphabetically.
    -   Allow copying text in Information panel to clipboard.
    -   Open the global configuration by default when navigating to the Modules panel.
    -   Ask to save parameters before switching the configuration mode.
    -   Report empty parameters not as errors but give corresponding information.
    -   Add checkbox to exclude global parameters from searching.
    -   Add command-line help invoked with `-h`/`--help`.
    -   Add command-line option `-p` for selecting a panel during startup.
    -   Add command-line option `-m` for displaying module configuration parameters or
        binding profiles according to the selected panel.
    -   Add command-line option `-s` for navigating to a station in the Bindings panel
        during startup. Along with `-m` the parameters of the respective module are
        shown.
    -   Add command-line option `--parameter` for navigating to the given parameters
        during startup in combination with `-p` and `-m`.
    -   Set cursor position to parameter input field when starting to edit.
    -   Add file and directory browser for parameters of type `file` and `directory`,
        respectively.
    -   Add a line editor for adjusting or copying parameters. The line editor is
        invoked by clicking on the parameter name.
    -   Add a data and time picker for configuration parameters of type `time`.
    -   Add combo boxes for configuring parameters where type is a list except for list
        of files and directories.
    -   Allow selecting parameter values in drop-down menu when `values` is defined for
        a configuration parameter.
    -   Show color and add a color editor for configuring parameters where type is
        `color`.
    -   Report by an information text when configuration parameters are read from
        file by include statement in module or binding configuration file.
    -   Except for standalone modules report by an information text when configuration
        parameters starting with `module.trunk` are found in module configuration file.
-   scmvx
    -   Add networks and stations menus to map and main menus.
        -   Save network and station codes of stations with issues to file or clipboard.
        -   On demand show stations where all streams have end times in the past.
        -   Allow filtering of networks by network code.
    -   Select overlaying stations and events from list.
    -   Confine station selection to visible stations.
    -   Print important event parameters in event info window.
    -   Open event info dialog when clicking on latest event widget.
    -   Add enabled and disabled stations to the status menus.
    -   Add a search item to station status actions.
    -   Allow enabling/disabling stations.
    -   Update Station information window.
    -   Add picks to traces in station info.
    -   Add report generation for all stations.
    -   Clicking on latest event widget centers the map around the event and
        shows event details.
    -   Allow hiding the last event widget by configuration of
        `events.showLatestEventWidget`.
    -   Indicate the number of shown vs. the number of available stations with currently
        open epoch in an interactive filter button when filtering networks.
    -   Fix showing stations on map after searching.
    -   Allow filtering station search by their visibility on map.
    -   Optionally allow searching stations for currently closed stations.
-   scolv
    -   Add felt report editor in "Commit with options" which will populate
        the `event.description["felt report"]` attribute.
    -   Add `feltReport` to custom commit options of the configuration.
    -   Add fixed depth presets configurable via `olv.fixDepthPresets`. 
    -   Add `olv.commonEventTypeCertainties` to configure commonly used event type
        certainties which will be on top of the selection list. Similar to
        `olv.commonEventTypes`.
    -   Set default messaging target groups for picks and amplitudes
        to LOCATION to prevent a race condition in scmag which could
        have caused duplicate magnitudes.
    -   Align TTT handling between Picker and Amplitude views.
        -   TTT fallback to compute with depth 10m instead of 1m.
        -   TTT fallback to compute with depth 10m only on out-of-range exception.
        -   Use station elevation in amplitude view.

## 7.3.1

-   trunk
    -   Fix LOCSAT relocation from picks which caused the pickIDs
        of the arrival to be the index and not the publicID of the
        referenced pick.
-   scmvx
    -   Fix real-time station color updates.

## 7.3.0

**Important**: The `LOCSAT` locator does not take backazimuth and slowness of
               a pick into account by default, see below.
               It is recommended to only activate that behavior in GUI
               applications. As an automatic extraction of those features can
               be unreliable, they cause more damage w.r.t. locator results
               than they are of particular help.

```SC_API_VERSION 17.3.0```

-   trunk
    -   Fix messaging connection infinite loop when invalid frames have been
        received. This has been visible in the application log with
        endless "Received PONG frame???" entries.
    -   Separate FDSNWS POST requests by only LF and not CRLF as some
        servers do not support the latter but all servers tested support
        LF only.
    -   Disable usage of backazimuth and slowness by default in LOCSAT
        locator. It needs to enabled explicitly with
        ```
        LOCSAT.usePickBackazimuth = true
        LOCSAT.usePickSlowness = true
        ```
    -   Add Seedlink4 recordstreams 'slink4' and 'slink4s'.
-   scautopick
    -   Add option `allowSPickersWithDetections` to allow the creation of
        S picks even without P picks (not detections).
-   scevent
    -   In contrast to previous versions, `-O` and `-E` sent updates
        unless `--test` is explicitly given. Previous versions never
        sent updates in combination with those options.
-   sceplog
    -   Remove explicit newline rendering which can interfer with
        XML output.
-   scevtls
    -   Add creationTime as fallback to database query if `--modified-after`
        is being used, thanks to Mathijs Koymans / KNMI.
-   scxmldump
    -   Only disable messaging connection if database URI is given
        explicitly otherwise the messaging connection is used to
        retrieve the database connection.
-   fdsnxml2inv
    -   Add support for partial restricted status.
-   ql2sc
    -   Fix updating of event name and event operator comment if
        `syncEventAttributes` is set to `true`.
-   scardac
    -   Improve performance and fix duplicate segments on rescan.
-   locrouter
    -   Allow multiple region profiles to reference the same locator-profile
        combination.
-   GUI
    -   Add optional eventlist highlight rules.
    -   Fix beachball forward projection, e.g. for station symbols or
        tensor axis.
-   scolv
    -   Remove default visibility of status column from arrival table.
    -   Set default messaging target groups for picks and amplitudes
        to LOCATION to prevent a race condition in scmag which could
        have caused duplicate magnitudes.
    -   Fix freeze if a station magnitude has been added dynamically
        to the currently selected magnitude.
    -   Fix arrival table tooltip creation time which was actually the
        pick time.
-   scmvx
    -   Do not update ground motion symbol color if station is disabled.
-   nettab
    -   Fix API compatibility.

## 7.2.3

-   fdsnws
    -   Fix start up.

## 7.2.2

-   scmaster
    -   Fix possible segmentation fault which occurred with many sessions
        connecting at the same time.
-   trunk
    -   Issue warning and abort waveform processing if time windows are
        empty.
-   scolv
    -   If travel times cannot be computed and the origin depth is negative,
        try again with depth of 1m in amplitude review window when adding
        stations.
-   scconfig
    -   Update parameter tooltip after its value has changed.
-   scmvx
    -   Reset view with Ctrl+N rather than just N.
    -   Render beachballs on balls if focal mechanism is available.
-   scart
    -   Fix possible exception when data for a particular requested time
        window is not available.
    -   Fix logging of record end time. Due to a typo record start time
        has been used instead.

## 7.2.1

-   scevent
    -   Fix regression which prevented events from being created.
-   swig
    -   Update Python wrapper with latest API

## 7.2.0

**Important**: DO NOT INSTALL THIS VERSION as `scevent` contains
               a severe bug preventing events from being created.

```SC_API_VERSION 17.2.0```

-   installation
    -   Add utils.ipp file.
-   trunk
    -   Update cities.xml w.r.t. country ID and population data.
        Thanks to Mustafa Comoglu for providing the update.
-   scconfig
    -   Fix bindings drag & drop when using Wayland instead X.
-   scevent
    -   Fix bug that caused wrong event updates and error messages in `scmaster`,
        in particular: `Event ‘agency2026abcd’ already stored in database`.
-   scinv
    -   Fix logging of source files when checking overlapping epochs.
-   GUI
    -   Add pause/resume button to LogManager.
-   scolv
    -   Show evaluation status in pick tooltip.
    -   Show pick comments in pick tooltip.
    -   Add shortcut 'A' to toggle amplitude annotations on picker
        cursor. The annotations show the value of the trace under the cursor
        as well as the spectrogram amplitude if enabled.
-   scqcv
    -   Left align stream column.
-   scmvx
    -   Improve synchronization of current event layer with event list.

## 7.1.2

```SC_API_VERSION 17.1.2```

-   trunk
    -   Fix exception if timezone information is not available.
        Time parsing for applications will now fail without
        crashing the application.
-   scheli
    -   Fix recordstream requests in combination with capture mode.

## 7.1.1

-   trunk
    -   Enable empty database URLs again. This is especially important
        when using commandline options such as `-d postgresql://`.
-   GUI
    -   Disable LogManager context menu to hide the toolbar. Otherwise
        it cannot be restored without touching the configuration file.

## 7.1.0

```SC_API_VERSION 17.1.0```

-   seiscomp
    -   Fix setup command with module plugins.
-   doc
    -   Fix modules descriptions w.r.t. units.
    -   Improve module descriptions by providing possible value sets.
    -   Replace IRIS with EarthScope.
    -   Update figures and references.
-   trunk
    -   Fix seedlink recordstream connection to respect the requested
        record datatype.
    -   Add NSLC to warning message of miniSEED decoding.
    -   Fix miniSEED int16 decoding in combination with byte swapping.
    -   Log errors of database URL if it cannot be decoded correctly.
    -   Fix FDSNWS recordstream w.r.t. to redirects which could have
        caused infinite loops.
    -   SWIG Python wrappers are now generated with SWIG 4.4.1
        to fix an issue caused by SWIG 4.3.
    -   Fix Python wrappers for optional TravelTime.azi attribute
    -   Handle environment variables in configuration files correctly
        when parsing lists.
    -   Improve SDSArchive start time search stability when dealing with
        files contained records of mixed record length.
    -   Allow empty URL hosts to enable `-d postgresql://` again.
    -   Install schema 0.14 XML files.
-   GUI
    -   Fix typos in ProcessManager.
    -   Do not exit application if child processes are still running.
        Instead open the ProcessManager and aks if exit should be aborted
        or all child processes should be killed.
    -   Add LogManager to manage and inspect logging output in each
        GUI application.
    -   Add two new shortcuts to open process manager (alt+ctrl+p) and
        logging manager (alt+ctrl+l).
    -   Avoid duplicate entries when building legends from spatial/vector.
    -   Fix error if duplicates are given in `eventlist.visibleColumns`.
    -   Update icons.
-   scmaster
    -   Fix crash in combination with concurrent connections.
-   NLL
    -   Fix crash.
-   scolv
    -   Use correct publish icon.
    -   If travel times cannot be computed and the origin depth is negative,
        try again with depth of 1m and render the blue markers (predicted
        arrival time) with a dashed pattern.
-   scrttv
    -   Add amplitude mode which shows the currently hovered amplitude per
        trace.
    -   Add axis rendering with profiles.
-   scmvx
    -   Make framesize of triggering station symbol configurable with `stations.triggerFrameSize`.
    -   Set default trigger timeout to 900s.
    -   Render triggering station symbol on top of non-triggering station symbols.
-   scevtls
    -   Set correct return code.
    -   Add option --origin-count listing number of origin references per event.
    -   Output data while iterating over result set to reduce memory consumption.
    -   Support filter for unknown/empty event type.
-   scevtstreams
    -   Add option to only consider used arrivals.
    -   Read multiple events, via -E an/or by file.
-   scbulletin
    -   Fix scautoloc3 output if depth is zero.
-   scautopick
    -   Add support for additional publicIDPattern tokens.
-   scevent
    -   Populate "region name" with custom regions only if `populateFERegion=true`.
-   scconfig
    -   Fix crash when changing from a station binding to a profile.
-   scqcv
    -   Fix crash if a values uncertainty is not set.
-   iLoc
    -   Update to version 4.3.

## 7.0.3

-   fdsnws
    -   Fix event query crossing date line.
-   GUI
    -   Update splash screen again: add a dark border to better
        distinguish the splash screen from a light background.
    -   Fix ProcessManager icon rendering with hDPI displays.
-   trunk
    -   Fix SSL client connection with SNI routing.
    -   Redirect FDSNWS requests on all 3xx response codes.
    -   Fix `seiscomp setup` if database storage is not enabled.

## 7.0.2

-   trunk
    -   Set correct defaults for Ms\_20 amplitude.
    -   Set minimum depth for MLc to -10 kilometers.
    -   Update ML, MLv, MLc, Ms\_20 descriptions.
    -   Update stdloc descriptions.
    -   Disable command line parameter guessing which breaks
        overriding configuration parameters, e.g. `--de` has been
        accepted as `--debug`.
-   scmaster
    -   Fix MYSQL setup if root password is provided.
-   scconfig
    -   Fix compilation with Qt5.
    -   Fix crash when reloading the configuration and
        selecting binding profiles.
    -   Add splash screen.
    -   Take aliases into account when populating structures
        such as magnitudes and amplitudes.
-   GUI
    -   Use new splash screen.
    -   Consider HDPI displays when rendering focal mechanism
        map symbols.
    -   Fix record border rendering which now default to 'box' again.

## 7.0.1

-   trunk
    -   Add 0.14 schema and QuakeML XSLT scripts.
    -   Fix Python wrapper to allow access to complex arrays again,
        e.g. `ResponsePAZ().poles().content()`.
-   GUI
    -   Use process manager for event list export.
    -   Fix crash if no map tiles are configured or available.
-   scconfig
    -   Do not initialize panels anytime they are shown. Do that
        only initially.
-   scqc
    -   Fix default configuration file: replace `True` with `true`
        and `False` with `false`.
-   scwfparam
    -   Fix default configuration file: replace '1' with 'true'.


## 7.0.0

**Important**: `scevent` removed "gfz" as default `eventIDPrefix`. The new
                prefix is just an empty string and will render eventIDs like
                "2025abcd". If you haven't configured the `eventIDPrefix` in
                `scevent.cfg`, then your eventIDs will change! This is not a bug
                but an intended behavior. The "gfz" prefix should be solely
                used at GFZ and not at any installation using the defaults.

```SC_API_VERSION 17.0.0```

With this version we add support for Qt 6 of all GUI applications. Binary
distributions will build against the Qt version which is available by default in
the respective Linux distribution, either Qt 5 or Qt 6.

The database schema changes from version 0.13.2 to 0.14. This basically
incorporates the addition of a new object `Catalog` as part of the
EventParameters datamodel and changes indexes from object `QCLog`. Both objects
are not yet used in SeisComP and they are added as basis for new features. The
database schema applies changes in its datatypes: BLOBS will be converted to
LONGTEXT (MySQL) or TEXT (PostgreSQL, SQLite3). The database migration to schema
version 0.14 can be a long lasting operation so please schedule a downtime of
your system accordingly.

Furthermore the foreign key constraints from a concrete type table like Origin to
the Object table is removed. This constraint was never required by SeisComP itself
as it takes care of correct removal of all derived table rows but it introduces a
performance penalty when deleting objects. Dropping the constraint might affect
custom database scripts which rely on it. Please be aware of that change.

-   processor architecture
    -   Support ARM processors in addition to x86.
-   seiscomp
    -   Fix module count with `seiscomp status`.
-   documentation
    -   Consider new parameters `values` and `range` in description of
        configuration and command-line parameters which will be highlighted in
        documentation and exposed in scconfig.
-   trunk
    -   Drop database foreign key constraint which is actually not required and
        may reduce performance.
    -   Use LOCSAT/iasp91 travel time table as default for generic travel time
        computation rather than libtau.
    -   ITAPER(): Support time spans with double precision, update filter
        documentation.
    -   Application CLI option `-q, --quiet` took an argument which was not
        correct. It has been converted to a switch without argument.
    -   Speed up trace rendering for large number of records.
    -   Add support for reading GeoJSON and BNA in Flinn-Engdahl region polygons
        in the directories @DATADIR@/fep or $HOME/.seiscomp/fep.
    -   Add support for reading fep files in the directories
        @DATADIR@/spatial/vector or $HOME/.seiscomp/spatial/vector.
    -   Log each SQLite3 statement to debug if "debug" option is passed to URL.
    -   Add Catalog support to datamodel.
    -   Add options attribute to description of configuration parameters which
        can be be evaluated, e.g., by scconfig.
    -   Output proxy recordstream URL if dec:// or resample:// is being used.
    -   Fix crash in dec:// and resample:// if a record without data is received.
    -   Add support for custom logging output implementations through plugins.
    -   Remove BSON support and libbson dependency.
    -   Remove Arclink RecordStream support.
    -   Corrected Flinn-Engdahl region names and unnecessary and inconsistent
        abbreviations.
    -   Add support for miniSEED in version 3
        (<https://docs.fdsn.org/projects/miniseed3/en/latest/>) by most modules.
    -   Add process manager which is available in all GUIs triggering external
        processes. The feature is currently only available with the new custom
        actions.
-   mainx
    -   Add new software repository for new modules and plugins developed
        by gempa GmbH.
-   fdsnws
    -   Add JWT authentication.
-   scmsdemux
    -   New module in mainx repository for demultiplexing miniSEED data which
        are written to individual files.
-   scmvx
    -   Add new module to mainx repository as a successor of scmv.
-   scmv
    -   Handle unset origin.depth and do not crash.
    -   Deprecate this module. Future features will be developed for scmvx.
-   amplitudes/magnitudes
    -   Add `minPeriod` and `maxPeriod` to amplitude type configuration. Both
        are checked against the measured period to skip emitting amplitudes which
        are outside the allowed period range.
    -   Support configuration of distance and depth ranges by `minDist`,
        `maxDist`, `minDepth` and `maxDepth` for all amplitudes and magnitudes.
        The actual lower and upper limits depend on amplitude and magnitudes
        types.
    -   Support SI units in amplitude and magnitude configuration for `minDist`,
        `maxDist`, `minDepth` and `maxDepth`.

        ```
        amplitudes.MLv.maxDist = 8deg
        amplitudes.MLv.maxDepth = 80km
        ```

    -   Support amplitude data conversion without `enableResponses = true`,
        e.g., when computing amplitudes on acceleration data. This implicitly
        includes support for amplitude updates for such data.
    -   Disable amplitude computation if regions are configured but all are disabled.
    -   Check mb/mB distance and depth limits in setup for amplitudes and
        magnitudes.
    -   MLc:
        -   Add correction terms `c6` und `H` for considering vertical distance.
        -   Consider source depth instead of vertical distance between station
            and origin for computing h.
        -   Add correction terms `c7` and `c8` for exponential decay.
        -   Update documentation with new style.
-   ql2sc
    -   Add FocalMechanismReference to event for the preferred focal mechanism to
        force association.
-   GUI
    -   Add Qt6 support.
    -   Support HDPI scaling modes.
    -   EventLists support passing the IDs of events in selected rows to an
        external script which can be configured with `eventlist.scripts.export`.
    -   Add CSV table header information when exporting from the event list.
    -   Hypocentral instead of epicentral distances may be shown if configured
        with `scheme.distanceHypocentral`.
    -   Allow map zooming with Shift + left mouse + dragging (rubber band).
    -   Fix segmentation fault if the magnitude table should be sorted and
        station magnitudes could not be found in the database or memory.
    -   Support saving map measurements as GeoJSON by default and in addition to
        BNA.
    -   Add support for built-in SeisComP icons as map symbols.
    -   Print map symbols in map legends.
    -   Add external process manager to each GUI application which will track
        and list all executed processed ran by the application. As this will
        require cooperation with the application, not all started processes might
        be listed there. Applications will be translated over time.
-   scesv
    -   Support station annotations (Shift+F9).
-   scolv
    -   Remember position of zoom window in Picker window when changing event
        while the Picker window remains open.
    -   Focal mechanisms show the station distribution on the map if station
        display is enabled (F9).
    -   Add LQT rotation to picker.
    -   Fix bug in picker when hidden unassociated picks become visible again after
        transferring a solution to the locator window.
    -   If `olv.locator.presetFromOrigin = true` then the locator will be selected
        according to the methodID and earthModelID. If that is not found then
        the default locator will be set again rather than keeping the last selection.
    -   Set OriginLocatorView depth type to "depth type set by locator" when
        presetFromOrigin is true and the depth type is unset, resetting the state
        of the origin set before.
    -   Add tooltip with attribute content to method and earthModel label to
        allow inspecting long strings which do not fit into the label itself.
    -   Add more flexible "Add station" dialog in picker which allows to filter
        identifiers, network and station types and sensor units.
    -   Add more options to control initial picker behavior.

        ```
        picker.rotation = ZRT
        picker.unit = Velocity
        picker.limitFilterToZoomTrace = true
        olv.loadAdditionalStations = true
        ```

    -   Increase precision to milliseconds for the following picker configuration
        values:
        -   `picker.preOffset`
        -   `picker.postOffset`
        -   `picker.minimumTimeWindow`
    -   Add `picker.auxiliary.profile` which supports multiple profiles to define
        and check for auxiliary channels.
        -   Add controls to explicitly load auxiliary profiles
        -   Add controls to toggle visibility of auxiliary profiles
    -   Add spectrogram settings like in `scrttv` in a dockable widget
        (Ctrl+Shift+S) and remove the very basic spectrogram settings from the
        toolbar.
    -   Add optional allow-/deny list for phases to be imported to ImportPicks
        dialog.
    -   Add default configuration options for "Import picks" dialog.
    -   In Location tab add shortcuts to open picker (P), compute magnitudes (M)
        and relocate (R).
    -   Allow to unset the preferred focal mechanism in event editor
    -   In phase and amplitude picker windows rework icons and replace old
        image-based icons with new scalable SVG colored icons.
    -   In phase picker window add amplitude level output label which can be
        grabbed by, e.g., Text2Speech tools to support picking for users with a
        visual impairment. This feature must be activated with
        `picker.showAmpLevel = true`.
    -   Add custom menu actions allowing to configure scolv with an unlimited
        number of custom actions. Adding any custom action will add an entry in
        a list of actions of new *Run* button generated next to the Relocate
        button.
-   fdsnxml2inv
    -   Set default start date to 1902-01-01 rather than 1980-01-01 if a start
        date is not specified for the StationXML node.
    -   Use best precision when showing number differences in warnings.
-   invextr
    -   Add command-line option `--output`.
    -   Update documentation on removing unassociated sensor, data logger and
        response information.
-   scamp
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
-   scautoloc
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
-   scautopick
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
-   scdb
    -   Add option `-x` to wipe out all child objects of a public object from
        database. This option might make the most sense on `Inventory`,
        `EventParameters` or `Config`.

        ```
        $ scdb -d localhost -x Inventory
        ```

-   scevent
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
    -   Add command-line option `--reprocess` for ignoring event objects in
        input along with `--ep`.
    -   Add `eventAssociation.enablePreferredFMSelection` option to control
        whether the preferred focal mechanism should be assigned automatically
        or not.
    -   Remove "gfz" as default `eventIDPrefix` and use an empty string.
-   scmag
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
    -   Fix segmentation fault when processing arrivals without distance.
-   screloc
    -   Add configuration parameter `picks.streamsSetUnused` and command-line
        option `--streams-set-unused` for setting arrivals to unused based on
        the given stream IDs which are compared with the referenced picks.
-   screpick
    -   Add command-line option `--formatted` for generating formatted XML along
        with `--ep`.
-   scconfig
    -   Rework layout and design and replace icons with redesigned SVG versions.
    -   Make parameter search a much more useful function which now supports
        navigating through all hits and also allow to search in descriptions and
        values.
    -   Evaluate the parameter attributes type, range, values and options
        during startup and when modifying values. Notifications are printed to
        stderr and in the parameter evaluation text.
    -   Support importing inventory from any FDSNWS source directly in the
        Inventory panel.
    -   Add hotkeys 1-6 for switching panels.
    -   Indicate selected and opened binding profiles in all sections of the
        bindings panel by coloring icons.
    -   Deactivate the mode change field and edit menu. The configuration mode
        can still be changed by the new `Switch mode` button.
    -   Add relevant SeisComP and system variables and software details to the
        information panel.
-   scxmldump
    -   Add option `--with-root` for also adding the top-level object of the
        object dumped in combination with `--public-id`.
    -   Add `--public-id` and `--with-childs` to export an object by its publicID
        from the database. This will even work with database extensions by
        loading the corresponding plugins such as `dmsm`.
-   scdumpobject
    -   Tool removed entirely. The functionality has been added to scxmldump.
-   scwfparam
    -   Add support for custom list of periods.
-   LOCSAT
    -   Rewrite old code to support re-entrant processing and dynamic station
        count.
    -   Improve performance.
    -   Add PKiKP and PKIKP phases.
    -   Update PKKP table.
    -   Support custom phase list via [model].ph file.
    -   Add SEISCOMP_LOCSAT_TABLE_DIR variable to override the location of
        LOCSAT travel time tables.
-   NLL
    -   Allow the use of SAVE_NLLOC_EXPECTATION.
-   iLoc
    -   When reading a local velocity model file, if CONRAD is not specified,
        the index of the Conrad discontinuity was not set properly, therefore iLoc
        assumed the very first depth as the Conrad thus preventing the calculation
        of Pg/Sg phases. The calculation of travel times from a local velocity model
        was restricted to up to 6 degree distance.
        The Conrad discontinuity is no longer set to the surface when CONRAD is not
        specified in the local velocity model. Travel-time calculations from local
        velocity models now extended to 10 degrees.
    -   Add `iLoc.usePickUncertainties` and `iLoc.defaultTimeError` to description.
-   doc
    -   Replace Sphinx m2r2 with sphinx_mdinclude
-   diskmon
    -   Fix stopped modules counter for diskmon.
-   documentation
    -   Replace Sphinx m2r2 with sphinx_mdinclude
    -   Consider new parameters `values` and `range` in description of
        configuration and command-line parameters which will be highlighted in
        documentation and exposed in scconfig.
-   seedlink
    -   Change default server address of chain plugin to geofon.gfz.de.

## 6.9.4

-   smaster
    -   Another fix of a potential segmentation fault in combination with
        many concurrent sessions connecting simultaneously.

## 6.9.3

-   scmaster
    -   Fix possible segmentation fault which occurred with many sessions
        connecting at the same time.

## 6.9.2

-   trunk
    -   Fix SSL client connection with SNI routing.
    -   Redirect FDSNWS requests on all 3xx response codes.

## 6.9.1

-   trunk
    -   Fix crash in decimation and resampling if a record without data is received.
    -   Fix TimeSpan rounding in combination with negative numbers.
-   fdsnws
    -   Fix data segment query for start and end times with milli second precision.

## 6.9.0

```SC_API_VERSION 16.4.0```

-   fdsnxml2inv
    -   Fix samplerate conversion from double to fraction.
-   scmv
    -   Fix crash if origin depth is not set.
-   fdsnws
    -   Fix data availability sort for Python >= 3.13.
    -   Fix conditional station requests. Requests involving the
        If-Modified-Since header failed since Twisted
        version 24.7. The http.stringToDatetime() now requires a
        byte string.
-   trunk
    -   Fix LOCSAT station correction file lookup if `SEISCOMP_LOCSAT_TABLE_DIR`
        environment variable is being used.
    -   Decode tokens when parsing a URL.
-   scevent
    -   Provide optional REST API to return the target event an origin would be
        associated to.

## 6.8.4

-   scevent
    -   Read `eventAssociation.minimumScore` from configuration.

## 6.8.3

-   caps_plugin
    -   Exit if pipe to `seedlink` is broken.
-   trunk
    -   Fix crash with empty filter parameter list and newer
        C++ compiler versions.
    -   Do not call combined:// real-time recordstream with zero
        requests.

## 6.8.2

-   scolv
    -   Attempt to fix a crash that is indicated by the terminal output:

        ```
        QThread: Destroyed while thread is still running
        ```

## 6.8.1

-   scconfig
    -   Allow parenthesis as profile names, e.g. for amplitude
        profiles.

## 6.8.0

-   NonLinLoc locator plugin
    -   Allow `SAVE_NLLOC_EXPECTATION` in NLL configuration
        files.
-   scwfparam
    -   Add support for custom list of periods.
-   LOCSAT
    -   Fix bug when a function with only one sample is
        interpolated. That usually lead to location
        errors such as "SVD routine can't decompose matrix".

## 6.7.9

-   trunk
    -   Fix crash if a transfer function is created from a poles and zeros
        response with either empty poles or empty zeros caused by a certain
        compiler version and configuration.

## 6.7.8

-   trunk
    -   Fix QuakeML NodalPlanes export: add `preferredPlane` attribute.
    -   Fix crash when serializing empty array as binary streams. This
        crash occurs only on some target builds caused by a certain
        compiler version and configuration.

## 6.7.7

-   LOCSAT
    -   Update PKKP table
    -   Add PKiKP and PKIKP table
    -   Add following phases to list of supported phases for which
        travel time tables exist (iasp91) or which are assigned by
        scautoloc: PKiKP, PKIKP, PKKP, pPKPab, pPKPbc, pPKPdf,
                   ScP, SKKP, SKP, SKSac, SKSdf, sPKPab, sPKPbc,
                   sPKPdf, sS
-   GUI
    -   Fix segmentation fault if the magnitude table should be sorted and
        station magnitudes could not be found in the database or memory.

## 6.7.6

-   trunk
    -   Fix URL parsing to allow empty hosts. This is
        in particular important to allows database
        URIs such as `sqlite3:///path/to/db`.

## 6.7.5

-   scmag
    -   Fix crash if arrival distance is not set

## 6.7.4

-   fdsnws
    -   Fix token authentication

## 6.7.3

This is a security update. If you are running scmaster exposed to
the public internet then upgrade! Previous versions allowed to
access files outside the configured media directory if a path was
requested like `http://localhost:18180/../../../../path/to/other/file`.

-   trunk
    -   Resolve database multithreading access issue which did
        not affect current applications.
    -   Fix security issue with scmaster: scmaster HTTP interface
        returned files outside its media directory if requested.

## 6.7.2

-   packaging
    -   Add LICENSE and LICENSE.html to the package (again)

## 6.7.1

This version converts the database schema to version 0.13.2.
The datamodel has not changed only the representations of
datamodel attributes in the database. Specifically we convert
Comment.text and JournalEntry.parameters from blob to text fields
which represents what is actually stored there.
Furthermore PostgreSQL does not accept certain input characters
when dealing with blobs which where actually "misused" as large strings.
There are other places where this statement holds as well but they
will be tackled in future updates.

-   trunk
    -   Add missing migration scripts to database schema 0.13.2

## 6.7.0

-   trunk
    -   ITAPER(): Support time spans with double precision, update filter
        documentation.
    -   Add option `amplitudes.[type].considerUnusedArrivals` which if enabled
        considers stations with unused (disabled) arrivals for amplitude and
        implicitly magnitude computations. Affects scamp, scmag and scolv.
    -   Add Router locator by locrouter plugin, see
        <https://github.com/SeisComP/common/blob/master/plugins/locator/router/descriptions/global_locrouter.rst>.
        -   The Router locator is a meta locator which selects an actual
            locator based on region profiles configured in GeoJSON or BNA
            files.
        -   The locator supports both, the initial location based on a pick
            set and the relocation based on an existing origin. In case no
            origin is available an initial solution is calculated by a
            configurable locator followed by a relocation configured through
            region profiles.
-   ql2sc
    -   Add FocalMechanismReference to event for the preferred focal mechanism to
        force association.
-   scolv
    -   Set picker distance spinbox precision to 1 decimal.
    -   Fix bug in picker when hidden unassociated picks become visible again after
        transferring a solution to the locator window.
    -   If `olv.locator.presetFromOrigin = true` then the locator will be selected
        according to the methodID and earthModelID. If that is not found then
        the default locator will be set again rather than keeping the last selection.
    -   Set OriginLocatorView depth type to "depth type set by locator" when
        presetFromOrigin is true and the depth type is unset, resetting the
        state of the origin set before.
-   fdsnxml2inv
    -   Set default start date to 1902-01-01 rather than 1980-01-01 if a start
        date is not specified for the StationXML node.
-   iLoc
    -   When reading a local velocity model file where CONRAD is not specified,
        iLoc still assumed the existence of the Conrad discontinuity and set it
        to the very first layer. This prevented the calculation of Pg/Sg phases.
        The calculation of travel times from a local velocity model
        was restricted to up to 6 degree distance.
        The Conrad discontinuity is no longer set to the surface when CONRAD is not
        specified in the local velocity model. Travel-time calculations from local
        velocity models now extended to 10 degrees.
    -   Add `iLoc.usePickUncertainties` and `iLoc.defaultTimeError` to description.
-   ew2sc
    -   Set `Arrival.timeUsed` attribute.
-   doc
    -   Replace Sphinx m2r2 with sphinx_mdinclude
-   diskmon
    -   Fix stopped modules counter for diskmon.
-   scmaster
    -   Fix MYSQL utf8mb4 collation: the database setup allows to define
        the database character set.
        The option 'utf8mb4' did not define a collation. The default
        collation for utf8mb4 is typically 'utf8mb4_general_ci' which
        is case insensitive. This results in possible public id
        collisions. This change explicitly set the collation to
        'utf8mb4_bin'.

## 6.6.3

-   bindings2cfg
    -   Fix broken offline mode when `--module-name` is not provided.
-   iloc
    -   Fix RSTT linking issues with Ubuntu 24.04.

## 6.6.2

-   fdsnxml2inv
    -   Fix crash if decimation is not set.

## 6.6.1

-   scolv
    -   Fix mb magnitude computation in amplitude review window
        which showed magnitudes based on uncorrected amplitude
        values.

## 6.6.0

```SC_API_VERSION 16.3.0```

-   seiscomp
    -   Always remove run- and pid-file upon seiscomp stop.
    -   Do not resolve and remove configuration variables in `global.cfg`
        after `seiscomp setup`, e.g. `plugins = ${plugins}, abc`.
    -   Fix PostgreSQL database setup script which caused an error if the
        configured user does not yet exists as database role.
    -   Fix MYSQL setup script escape warnings.
-   Third Party
    -   Update libmseed to 2.19.8.
-   trunk
    -   Allow creating amplitude aliases by configuration of `amplitudes.aliases`
        in global module configuration and amplitude type profiles in global
        bindings.
    -   Add filter DURATION().
    -   Allow to disable SQLite3 disc syncrhronization to decrease time needed to
        save data in an SQLite3 database: `sqlite3:///path/to/file?sync=false`.
    -   Add support for all synchronous flags of SQLite3 (`sync=[normal|full|extra]`).
    -   Add option `amplitudes.[type].considerUnusedArrivals` which if enabled
        considers stations with unused (disabled) arrivals for amplitude and
        implicitly magnitude computations. Affects scamp, scmag and scolv.
-   scolv
    -   Replace operator comment input control with a text edit control which
        allows new lines. Furthermore the restriction of 160 characters has been
        removed from the input controls for operator comment and event name.
    -   Set spin distance precision to 1 decimal place in picker and amplitude
        picker.
    -   Increase number of visible event types in dropdown to 20 (default=10).
    -   Ensure all commonEventTypes are visible in event type dropdown.
    -   Fix initial locator profile parameter setup in locator setup window.
    -   Fix consistency of OriginLocatorView and PickerView with weight 0 arrivals.
-   scqcv
    -   Store filter string in QSettings.
-   scrttv
    -   Allow the configuration of `filters` with filter names displayed in the
        filter selection menu.
    -   Change sorting w.r.t. location and channel.
-   fdsnxml2inv
    -   Add inconsistency warning with decimation stages.
    -   Derive stream sampling rate from decimation stages if not given
        explicitly.
-   scalert
    -   Fix message string and value precision.
-   scart
    -   Fix option `--rename`.
-   scautopick
    -   Add configuration parameters `thresholds.minDuration` and
        `thresholds.maxDuration` for constraining pick generation.
    -   Allow adding custom comments to picks which can be evaluated by other
        modules. Requires the parameters `comment.ID` and `comment.text` to be
        configured.
    -   Fix crash in debug output.
    -   Add duration comment to pick of `thresholds.maxDuration` is configured.
-   scevent
    -   Add new plugin "evType" for setting event types based on comments of
        picks.
    -   Read and write journals with `--ep`.
-   scquery
    -   Fix query in documentation.
    -   Report if query does not require additional parameters.
-   screpick
    -   Add option `--ep` for XML playbacks.
-   scinv
    -   In check mode report streams without reference to data logger.
    -   Update table of checked objects in documentation.
-   scxmlmerge
    -   Add support for journaling and command-line option `--journaling`.
    -   Allow ignoring empty or other bad files by new command-line option
        `--ignore-bad-files`.
-   scvoice
    -   Fix message string and value precision.
-   GUI
    -   Fix rendering of line styles in map legends.
    -   Fix rendering of geofeature names when a feature is wrapped on the map.
-   iLoc
    -   Update documentation.
    -   Add scripts for installing iLoc auxiliary files with
        `seiscomp install-deps iloc`.
-   StdLoc
    -   Refuse locating with less than 4 picks.
    -   Update documentation.
    -   Improve parameter descriptions.

## 6.5.1

-   scalert
    -   Fix bug in message composition.
-   scevtlog
    -   Output pick comments.

## 6.5.0

```SC_API_VERSION 16.2.0```

-   seiscomp
    -   Support forming alias modules from GUI modules.
-   trunk
    -   Filter `INT` can be used without an argument (default 0).
    -   Add more filters: SUM, DT and SR.
    -   Allow negative frequency values for `BW*` and `BPENV` which
        resolve to `-freq * fsamp`.
    -   Remove deprecated module from `access.py`.
    -   Read homogeneous travel time configuration from application
        configuration.
    -   Fix unit conversion for confidenceEllipsoid in QuakeML exporter.
    -   Improve handling of connection errors in PostgreSQL database plugin.
-   amplitudes
    -   If IASPEI mode is enabled then Ms(BB) checks the period to be in the
        valid range of (3, 60).
    -   Fix crash in MLh if maxDepth is set greater than DEPTH_MAX.
-   GUI
    -   The commit with options dialog removes the "Fix magnitude type" checkbox
        and replaces it with the magnitude type dropdown. This affects the
        custom commit buttons when activated in combination with SHIFT or if
        the profile asks for confirmation. The configured preferred magnitude
        type will be preselected in the dropdown list.
    -   Fix background rendering of trace widget under some conditions
    -   Sychronize XML defaults with event list.
    -   Do not show tooltips for hidden trace widget markers.
    -   Add Pick.time.confidenceLevel to pick tooltip of the waveform picker.
-   fdsnxml2inv
    -   Add `--only-instruments` switch to ignore networks on output.
    -   Derive stream sampling rate from decimation stages if not given explicitly
        in the FDSNXML channel.
-   ql2sc
    -   Send EvPrefMw if Mw part of a moment tensor has been received as preferred
        magnitude. This fixes the `syncPreferred` switch.
-   scautoloc
    -   Fixed three memory leaks.
-   scalert
    -   Fix applying author filter.
-   scvoice
    -   Fix segfault during exit.
-   scxmldump
    -   Support dumping picks by publicID using `--pick`.
    -   Ignore unpreferred magnitudes with `-p`.
-   scrttv
    -   Add option `--3c` to show all three components of `detecStream`.
    -   Use consistent menu entry names.
-   stdloc
    -   GridSearch.cellSize replaced by GridSearch.numPoints.
    -   Default method is now LeastSquares.
    -   Add LeastSquares.depthInit (like LOCSAT locator).
-   screloc
    -   Add `allowAnyStatus` option to allow origins to be relocated
        without checking their evaluationStatus.

## 6.4.4

-   seedlink
    -   Fix invalid memory access in caps_plugin which prevented to start up
        correctly.
-   scardac
    -   Fix relative time parameter parsing.
-   scrttv
    -   Fix crash in combination with `-N`.
-   iloc
    -   Update link to aux files.
-   GUI
    -   The event list preserves the sorting mode and column after a reload.

## 6.4.3

-   scolv
    -   Fix network magnitude evaluation status dropdown update. Due
        to different sorting of the dropdown values the evaluation
        status has not been set correctly.

## 6.4.2

-   scqc
    -   Fix performance issue which can result in 100% CPU usage so that
        scqc cannot keep up with the input data rate.
-   trunk
    -   Populate Ms(BB) amplitude SNR attribute.

## 6.4.1

-   scevent
    -   Fix regression which causes a crash if a magnitude type should be
        fixed.

## 6.4.0

-   trunk
    -   Add Pipe record filter
    -   Take sensor location elevation into account when computing
        the hypocentral distance in amplitude time windows.
    -   Support shortened time formats for SeisComP and ISO time strings in
        function fromString() such as "2024-04-01 01" and 2024-04-01T01.
    -   Report an error if file recordstream is used without a regular file.
    -   Set host to localhost if empty in caps recordstream.
    -   Add CUTOFF() and STALTA2() to documentation of filter grammar.
    -   Add scripts for installing software dependencies for Ubuntu 24.04 which
        can be installed using seiscomp install-deps ...
    -   stdloc
        -   Reject locations on the grid boundary.
        -   Handle missing ttt for certain phases.
        -   Arrival distance must be epicentral not hypocentral.
        -   OctTree search optimization.
        -   Remove overwhelming log messages.
        -   Avoid rare but possible crush of eigv/chi2 code.
        -   Fix octtree search failures in case of very large cell sizes.
-   seedlink
    -   reftek plugin: expand max stream ID length to 5 characters.
    -   optodas: set gain frequency in inventory channel.
    -   serial: add maRam Weatherstation V1 support.
    -   mws: fix dft485 support.
-   scmaster
    -   Serve index.html when browsing a directory with HTTP.
-   scart, scdbstrip, scevtls, scevtstreams, scmssort, scorgls, scart, scsendorigin
    -   Allow all datetime formats support by Time.FromString.
-   scart
    -   Fix running in a loop when applying --check.
-   GUI
    -   Add preferred magnitude selection to "Commit with options" dialog.
    -   Populate AmplitudeView minSNR control with currently configured value.
-   scolv
    -   Add splitter between main view and event summary to be able to adjust the
        width of the event summary panel.
    -   Make the application content scrollable if the window width is smaller than
        the minimum required content width.
    -   Plot infrasound phases with inverted triangles.
-   scautoloc
    -   Prioritize picks over amplitudes when sorting both with identical
        creation times in playbacks using `--ep`.
    -   Initialize variables consistently with default configuration and
        description XML.
    -   Do not use horizontal slowness and backazimuth for relocating if arrival
        is excluded.
-   scamp
    -   Add parameter `amptool.streamFromBindings` to measure amplitudes
        on the global bindings channel instead of the picked channel.
-   scmag
    -   Sychronize default values with code and cfg.
    -   Add configuration parameter `summaryMagnitude.singleton` controlling
        whether a summary magnitude is computed from a single network magnitude
        or not.
-   scardac
    -   Fix PostgreSQL query.
-   scrttv
    -   Allow streams with undefined coordinates if region restriction is not used.
    -   Allow to read files from stdin with `scrttv -`.
-   fdsnxml2inv
    -   PoleAndZero.number and PolynomialCoefficient.number is optional.
    -   Add support for more flexible date and time strings.
    -   Add usage to help output.
-   fdsnws
    -   Add charset=utf-8 to all text-based content types.
-   scalert
    -   Add author filter. Thanks to Donavin97 for the contribution.
-   scevtls
    -   Allow searching for events by event type.
-   scevent
    -   Fix crash under some conditions. This crash was caused by configurations
        where remove and update operations were sent out of sync.
    -   Do not prefer magnitudes with evaluation status "rejected".
-   invextr
    -   Extract inventory based on start and end time.
-   msrtsimul
    -   Add option `-u, --unlimited` to allow forwarding non 512 byte miniSEED
        records.
-   gfs2fep
    -   Add new tool to convert BNA or GeoJSON vectors to fep format.
-   software dependencies
    -   Add support of Ubuntu 24.04.
-   documentation
    -   Add supported time formats in new section 'Time Formats'.

## 6.3.1

-   trunk
    -   Fix MYSQL reconnect when server went away.

## 6.3.0

-   seedlink
    -   Add OptoDAS plugin.
-   trunk
    -   Add new filter BPENV() for approximating envelopes.
    -   Add new filters RUD() and RND() for generating random signals with
        uniform and normal distribution, respectively. When apply to data, the
        data samples are replaced by the random signal. For adding noise use the
        '+' operator. Example: self+RUD(-10,10)>>BW(3,0.7,2).
    -   New time grammar operator, OT, for configuring amplitude-time windows.
    -   Handle negative channel gain: amplitude processors always return
        positive amplitudes.
-   scolv
    -   Add time and publicID to pick tool tip in picker.
    -   Handle single component positive dip. Traces will be flipped when
        transforming int ZNE.
-   GUI
    -   Handle negative gains. Traces will be flipped if values should be shown
        in gain units.
-   scdumpcfg
    -   The option `-P` supports lists, allowing to request the values for
        multiple parameters instead of only one.
-   scevtls
    -   Include created events in output without modified date using
        `--modified-after`.
-   scinv
    -   Report missing values for channel dip and azimuth,
    -   Report when both channel dip and gain are negative as this may be
        accomplished by positive values.
-   scevent
    -   The evrc (RegionCheck) plugin ignores but reports missing polygons
        instead of dropping the region check entirely.
-   iLoc
    -   Update iLoc code to version 4.2.
-   doc
    -   Add more details to amplitude time window configuration grammar.
    -   Add BPENV, RND and RUD filter.
    -   More details on magnitude average methods.
-   system
    -   Add libqt5printsupport5 dependency to Debian bases distributions.

## 6.2.1

-   scalert
    -   Fix crash on exit.
    -   Fix handling of `agencyIDs`: an empty string in the configuration file
        will allow any agency ID.
-   trunk
    -   Fix ML/MLc amplitude time window computation to raise an error if one
        component fails.
-   GUI
    -   Fix map legend generation from feature directories.
-   scolv
    -   Fix crash if an MT solution does not contain a derived origin.
-   hypo71
    -   Fix writing the correct number of stations and phases to new origins.

## 6.2.0

-   trunk
    -   Fix magnitude aliases for ML's in combination with different amplitude
        types. E.g. `MLderived:MLc:MLv` should work now.
    -   3C component detection by checking mutual perpendicular sensor
        orientations increased the tolerance from 1 degree to 5 degrees.
-   scconfig
    -   Allow checking individual inventory files in Inventory panel.
    -   Fix white space rendering in tooltips.
-   scolv
    -   Fix crash in amplitude review window under CentOS7
        caused by the measure type preselection introduced
        in 6.1.2.
-   scrttv
    -   Disable "Show picks/arrivals" actions if `showPicks`
        is set to `false`.
-   scardac
    -   Fix segfault triggered by stream filter.
    -   Use value of `0` in `maxSegment` parameter to disable segment limits.
-   scinv
    -   Fix reporting stream groups with other than 1 or 3 channels.
-   fdsnws
    -   Output full precision in event text format.
    -   Fix exception in availability access test.
    -   Fix authorization error.
    -   Add configuration option `inventoryCoordinatePrecision` allowing
        to obfuscate inventory geo coordinates.

## 6.1.2

-   trunk
    -   Populate SNR value of ML and MLc amplitudes.
    -   Fix reading amplitude regionalization regions, use
        `magnitudes.[type].regionFile` instead of `magnitudes.[type].regions` as
        in v4.
-   scolv
    -   Preselect measure type and combiner dropdown based on station bindings.
-   scesv
    -   Fix regression which prevented showing the current magnitudes when
        `showLastAutomaticSolution = true`.

## 6.1.1

-   scolv
    -   Fix station count update of Mw magnitude if a magnitudes has been
        recalculated in the magnitude view. Furthermore the Mw tab header
        updates correctly and shows the number of stations.

## 6.1.0

```SC_API_VERSION 16.1.0```

-   ql2sc
    -   Add configurable event synchronization delay parameter to avoid
        race conditions in cross connected setups.
-   scautoloc
    -   Consider configuration of LOCSAT locator interface, supporting
        deactivation of slowness, backazimuth parameters which may be obtained
        during phase picking.
-   seedlink
    -   Fix crash in chain plugin if mseed records with invalid header data are
        transmitted.
    -   Fix network code mapping in `sock_plugin`.
    -   Fix fifo path resolve in `mseedfifo_plugin`.
-   scesv
    -   Fix crash in combination with latest automatic
        origin display.
-   scdispatch
    -   Log if an object already exists in database so that a user can
        understand why nothing was dispatched.
    -   Remove all event objects from the list of objects when applying
        `--no-events` instead of removing the routing.
-   scardac
    -   Add `--nslc` option allowing to skip initial archive scan for
        available waveform stream IDs.
-   scinv
    -   Add test for stream orthogonality to the check command:
        -   The test is limited to streams with sensor type code G, H, L or N
            (second letter of channel code).
        -   Any 3-component stream group of the same epoch stream code being not
            orthogonal is reported. Deviations of up to 1 degree are tolerated.
            The test is diagnostic since data processing made on horizontal or 3
            components, e.g., for picking S phases or measuring ML amplitudes
            will rely on orthogonality and will deny any streams groups
            violating orthogonality.
        -   If 3-component streams exist for a sensor location, any epoch
            having 2 or more than 3 components for the same sensor location will
            be reported.
-   trunk
    -   Prevent RMHP() from crashing when time span is below sample interval.
    -   Magnitude regionalization for profile "world" can work without
        specifying a region file.
    -   Magnitude region check also includes minimum and maximum depth,
        transforming the 2D region test into a 3D region test.
    -   Expose parameter `amplitudes.iaspei` in global module configuration of
        scconfig.
-   magnitudes
    -   Add depth check to regionalization.
    -   Update documentation of concepts and tutorial.
    -   Update MLc documentation.
    -   MLv, ML, MLc: Test regionalized `logA0` parameters for old-style values.
-   seiscomp
    -   Remove support for Ubuntu 18.04 with `install-deps`.
    -   Switch `install-deps` to Qt5 with RHEL7.
    -   Resolve fifo path in `mseedfifo` plugin configuration to support
        `@ROOTDIR@` and other SeisComP directories.

## 6.0.5

-   seedlink
    -   Revert previous fix as it fixes one configuration but breaks another.
        Future versions will address this issue.
    -   Fix mseedfifo plugin setup that it can be used as regular plugin.

## 6.0.4

-   seiscomp
    -   Fix an issue with special characters in db password, etc.
-   scconfig
    -   Set red background also for checkboxes if the parameter is overridden.
-   GUI
    -   Fix spectrogram rendering with time normalization.
-   trunk
    -   Fix internal timer exceptions in combination with OSX.
    -   Remove duplicate CLI parameter `--shutdown-master-username`.
-   seedlink
    -   Add more channels and increase sample rate to 1Hz for vaisala protocol.
    -   Fix plugin update-config if global parameters are modified, e.g.,
        mseeedfifo plugin.

## 6.0.3

-   GUI
    -   Fix spectrogram update rendering w.r.t. time normalization.
    -   Fix zoom record time range display in amplitude view. When a new time
        range has been selected, e.g. via the time scale, then not the full time
        range has been set but only < 100% depending on the window size and
        screen resolution.

## 6.0.2

-   trunk
    -   Remove logging of database connection to not expose user accounts in log
        files.
-   scmaster
    -   Remove logging of of database connection in dbstore plugin to not expose
        user accounts in log files.

## 6.0.1

-   scmaster
    -   Fix database migration detection

## 6.0.0

```SC_API_VERSION 16.0.0```

With this version we drop Qt 4 support for all GUI applications.

The database schema receives a small update and will increase the schema version
to 0.13. In particular some new event types have been introduced:

-   volcano tectonic
-   volcanic long period
-   volcanic very long period
-   volcanic hybrid
-   volcanic rockfall
-   volcanic tremor
-   pyroclastic flow
-   lahar

SeisComP3 API support is deprecated and will be removed in the next major
version of SeisComP. This affects C++ includes like

```c++
#include <seiscomp3/core/datetime.h>
```

and Python imports like

```python
import seiscomp3.Core
```

They must be replaced with their SeisComP counterparts:

```c++
#include <seiscomp/core/datetime.h>
```

and

```python
import seiscomp.core
```

Changes:

-   trunk
    -   Configuration schema files
        (`@SYSTEMCONFIGDIR@/descriptions/[module].xml`) support extending
        available structures with plugins including selective name matching:

        ```xml
        <extend-struct type="Amplitude">
            <parameter name="param1" type="string"/>
        </extent-struct>
        ```

        or with matching structure names (here ML* including regular expressions):

        ```xml
        <extend-struct type="Amplitude" match-name="ML.*">
            <parameter name="param1" type="string"/>
        </extent-struct>
        ```

    -   Artificial origins: Allow pasting of hypocenter coordinates with high
        precision.
    -   Changed KM_OF_DEGREE constant according to WGS84 mean radius definition.
    -   Changed default values of Wood-Anderson instrument filter to
        recommendations by IASPEI magnitude group, 2011 and Uhrhammer et al., 1990.
        The change systematically reduces magnitudes by 0.13 when making
        use of amplitudes measured on waveforms corrected for Wood-Anderson
        seismometers with default.
    -   Remove `MYSQL_OPT_RECONNECT` option from MYSQL database driver to get
        rid of the deprecation warning by newer MYSQL client library versions.
        The automatic reconnect has been added to the driver code instead.
    -   Update `cities.xml`.
-   amplitudes
    -   Compute ML peak-to-trough and mb amplitudes according to IASPEI
        recommendations if configured with `amplitudes.iaspei = true`.
    -   Allow configuration of time windows based on time grammar.
-   magnitudes
    -   Simplify configuration of magnitude regionalization by global
        module configuration in scconfig.
    -   Allow creating magnitude aliases by configuration of `magnitudes.aliases`
        in global module configuration and magnitude type profiles in global
        bindings.
    -   Add a Magnitudes section to the documentation of concepts.
-   documentation
    -   Add subsection on locators to Concepts section.
    -   Add a tutorial on regionalization of magnitudes and aliases.
    -   Add section on time grammar for configuring time windows, e.g. for
        measuring amplitudes for magnitudes.
-   scesv
    -   Show event type information.
-   scquery
    -   Add option `--print-query-only`.
-   scdumpcfg
    -   Fix reading bindings from database without requiring a messaging system.
-   scevtstreams
    -   Add option `--nslc` for filtering the read phase picks by stream IDs.
-   Hypo71
    -   Add file rotator for log file defined by global parameter
        `hypo71.logFile`.
    -   Use `hypo71.logFile` consistently with @LOGDIR@/HYPO71.LOG.
-   seiscomp tool
    -   Add command `print variables` for printing internal SeisComP variables.
    -   Add documentation in section Utilities.
-   scolv
    -   Add restoring default amplitude-time windows in amplitude picker
        (Shift + W).
    -   Add resetting the length of the zoom window to the trace overview in
        amplitude picker.
    -   Preserve arrival definition flags (backazimuth, h-slowness) when committing
        from picker if a pick is not enabled.
-   scrttv
    -   Add spectrogram view
-   scmapcut
    -   Plot multiple events if given.
-   scart
    -   Fix reading miniSEED from stdin without -I as default.
-   scconfig
    -   Fix rendering of parameter tooltips and evaluation info boxes. This bug
        prevented special strings, e.g. "A < 12", to be displayed correctly.
-   scdbstrip
    -   Add option `--time-window`.
    -   Do not delete anything by default.
    -   Add daterange option `--daterange`.
-   scdispatch
    -   Add `--create-notifier` option.
-   GUI
    -   Fix removal of map legend
    -   Reset legends if geo feature layer is reloaded
    -   Add additional legend alignment options
    -   Support rendering of geo feature name next to symbols
    -   Drop Qt4 support
-   invextr
    -   Add option `--nslc`.
-   scevtls
    -   Add option `--input` loading XML and printing IDs of contained events.
-   scorgls
    -   Add option `--input` loading XML and printing IDs of contained origins.
-   scardac
    -   Rescan only those chunks modified since last scan.
    -   Add `--deep-scan` paramater to force rescan.
    -   Add `--to` and `--from` parameter to limit scan by record time.
    -   Add `--modified-since` and `--modified-until` parameter to rescan
        chunks modified in particular time window.
    -   Add options `--include` and `--exclude` for filtering waveforms by ID.
    -   Modernize code.
    -   Add test cases.
    -   Increase collector API version to 2.
-   screpick
    -   Add as new module.

## 5.5.19

-   trunk
    -   Fix MYSQL reconnect when server went away.

## 5.5.18

-   scdb
    -   Fix reading notifier messages from XML

## 5.5.17

-   scesv
    -   Fix regression which prevented showing the current
        magnitudes when `showLastAutomaticSolution = true`.

## 5.5.16

-   scolv
    -   Fix station count update of Mw magnitude if a magnitudes
        has been recalculated in the magnitude view. Furthermore
        the Mw tab header updates correctly and shows the number
        of stations.

## 5.5.15

-   seedlink
    -   Fix crash in chain plugin if mseed records with
        invalid header data are transmitted.
    -   Fix network code mapping in `sock_plugin`.
    -   Fix fifo path resolve in `mseedfifo_plugin`.

## 5.5.14

-   seedlink
    -   Revert previous fix as it fixes one configuration but breaks
        another.
    -   Fix mseedfifo plugin setup that it can be used as regular plugin.

## 5.5.13

-   seedlink
    -   Fix plugin update-config if global parameters are modified, e.g.,
        mseeedfifo plugin.

## 5.5.12

-   seiscomp
    -   Fix an issue with special characters in db password, etc.
-   trunk
    -   Remove duplicate CLI parameter `--shutdown-master-username`.

## 5.5.11

-   scmapcut
    -   Fix crash in combination with `-h`.

## 5.5.10

-   scrttv
    -   Fix associator locator solution update with Qt4 if either locator profile
        or depth has changed. This mainly affects RHEL7 builds. All other builds
        which are using Qt4 are affected as well.

## 5.5.9

-   scconfig
    -   Fix evaluated parameter value rendering if it contains characters
        like < or >.
-   scolv
    -   Fix setting the preferred magnitude from the magnitude view by selecting
        the magnitude tab and committing. Fix / release / fix did not work as
        expected with some database backends.

## 5.5.8

-   GUI
    -   Fix setting first enabled event in event list. This has caused application,
        e.g. scesv, to not update the current event if the type has changed to
        "not existing" or "other".
-   scolv
    -   Preserve arrival definition flags (backazimuth, h-slowness) when committing
        from picker if a pick is not enabled.

## 5.5.7

-   scolv
    -   Fix width of calculate amplitude window in combination with
        large recordstream URIs.
-   trunk
    -   Fix deadlock in concurrent recordstream which affected
        `balanced://` and `routing://`.

## 5.5.6

-   scbulletin
    -   Fix KML output which did not produce complete XML documents.

## 5.5.5

**IMPORTANT**: This fixes a regression of scamp introduced with version 5.5.0 which
               caused scamp to always compute new amplitudes for origin and their
               arrivals.

-   doc
    -   Update templates to build with latest Sphinx version. We tested against
        Sphinx 7.2.2 and required the following packages installed with pip:

        -   sphinx
        -   m2r2
        -   sphinxcontrib.bibtex

        The doctulils package must be installed in  version 0.20 or later in order
        to render the bib index correctly.
-   scart
    -   Run in import mode by default.
-   scamp
    -   Fix re-computation of amplitudes anytime a new origin is received. This restores
        the behavior of version < 5.5.0.
-   scevtls
    -   Support date format %F, e.g. `scevtls --begin 2023-09-13`.
-   scmapcut
    -   Plot all events from a given XML and not just the first one unless filtered
        with `--event-id`.
    -   Add `--without-arrivals` to plot only the origin symbol without stations.
-   trunk
    -   Fix computation of stdloc residuals.
    -   Allow stdloc LeastSquares to locate even with less iterations.
    -   Fix regression in MLc magnitude to correctly compute the hypocentral
            distance taking the sensor location elevation into account and also
            supporting negative source depths. In versions < 5.5.3 the source
            depth was clipped to 0 and the sensor location elevation did not
            contribute. In version 5.5.3 and 5.5.4 all depths were considered
            but without the sensor location elevation.

## 5.5.4

-   scamp
    -   Fix bug which prevented passing the origin information to
        the amplitude computation.
-   MYSQL
    -   Fix deprecation warning of the libmysqlclient w.r.t. `MYSQL_OPT_RECONNECT`.
-   trunk
    -   Output full database schema version including patch version
    -   Fix logging memory leak when the application class is initialized multiple
        times, usually in code implementing tests.
    -   Minor documentation fixes for stdloc.
-   scrttv
    -   Fix mouse selection of mode drop down menu.

## 5.5.3

-   trunk
    -   Add more debug output to magnitudes ML, MLv and MLc.
    -   Fix crash if distance for MLv.logA0 is out of range.
    -   Fix reading of MLc magnitude correction factors of
        regionalization profiles.
    -   Fix messaging re-connection deadlock that causes applications
        to hang forever after the messaging connection has been
        re-established.
-   GUI
    -   Show surface wave onsets in amplitude view.
-   scmag
    -   Fix description of `minimumArrivalWeight` for scconfig.
-   scdumpcfg
    -   Fix loading of shadowed application plugins, e.g. scqc, which
        caused issues when loading application specific plugins.
-   bindings2cfg
    -   Fix help text.
    -   Add commandline option `--create-notifier`. The notifiers can be added
        to the database using scdb allowing to import bindings while bypassing
        the messaging system.

## 5.5.2

```SC_API_VERSION 15.6.0```

-   documentation
    -   Add subsection on locators to Concepts section.
    -   Add a concepts section on magnitudes.
-   trunk
    -   Fix concurrent recordstream termination when data still available.
    -   Fix invalid ResourceUri for QuakeML arrival export.
-   scolv
    -   Announced feature of auxiliary channels from version 5.5.0 has been
        added which was left out accidentally.
    -   Select previous and next event buttons now consider only visible events
        in the event list. This is now similar to switching to the event list
        and selecting the event previous or next to the current event.
-   screloc
    -   Be more informative at INFO log level (`--ep` option).

## 5.5.1

-   scxmldump
    -   Stop warning about empty amplitude ID in station magnitude.
-   scrttv
    -   Fix `--start-at-now` and disable time window load actions with `--rt`.
    -   Fix crash if removed picks are associated with incoming origins.

## 5.5.0

```SC_API_VERSION 15.5.0```

-   deps
    -   Add Debian 12 support
-   seedlink
    -   Fix bug of win plugin which caused log entries 'invalid time' and did
        not forward data.
    -   Update libq330 for the q330 plugin.
-   trunk
    -   Add ML(IDC) and mb(IDC) magnitude implementation (ported from SeisComP3).
    -   Fix deadlock in messaging reconnect (scmp + scmps).
    -   Limit alias names to 20 characters if the module provides bindings.
-   GUI
    -   Fix bad performance of reading events into the event list in combination
        with Qt4.
-   scautoloc
    -   Do not consider picks with evaluationMode = rejected. Can be overruled
        by `--allow-rejected-picks`.
-   scamp
    -   Add option `--picks` for processing picks in playbacks with `--ep` while
        ignoring origins.
-   scbulletin
    -   Fix output of event type used in fdsnws format.
    -   Add option `--kml` for output in KML format.
    -   Add option `-o` for direct output to file.
-   scart
    -   Do not require an output archive when executing with `--test`.
-   scolv
    -   Add notion of auxilliary channels (configurable). Auxilliary channels can
        be skipped while adding stations in range because a minimum or maximum
        distance has not been reached.

        ```
        picker.auxilliary.channels = AB.*.*.*
        picker.auxilliary.minimumDistance = 0 # Optional, default 0
        picker.auxilliary.maximumDistance = 1 # Optional, default 1000
        ```

    -   Read journal entries also from offline XML files
    -   Fix regression in 5.4 which prevents the picker from resetting the
        amplitude scaling of the zoom trace when scaling to visible amplitudes
        with, e.g. 's'.
-   scrttv
    -   Add command-line option `--channels` for selecting channels to load
    -   Fix restoring the default display when loading files or reloading a
        new time range. Only the initially configured buffer size (e.g. 30 minutes)
        was used.
-   scqcv
    -   Remove unused parameters from descriptions, hence scconfig.
    -   Allow sorting by stream ID.
    -   Rename menu "Options" to "Settings".

## 5.4.0

```SC_API_VERSION 15.4.0```

-   deps
    -   Add RHEL 9 support
-   scconfig
    -   Preserve escaped characters when writing the configuration
    -   Fix reading variables when using includes
-   trunk
    -   Fix crash of SDSArchive in combination with e.g. `routing` recordstream,
        thanks to Luca Scarabello (SED/ETHZ).
    -   Fix fdsnws:// recordstream which caused the connection to hang and to
        not terminate.
    -   Improve GeoJSON parsing:
        -   Fix GeoJSON Point and MultiPoint parsing,
        -   Fix parsing of rank,
        -   Support for GeometryCollection,
        -   Support empty geometry definitions according to standard.
    -   Compute dtdd/dtdh values in LOCSAT travel time table implementation (Luca
        Scarabello (SED/ETHZ))
    -   Revert resolving all path variables with configuration files introduced
        with version 5.3. It caused to much conflicts and inconsistencies that we
        have decided to revert the "feature".
    -   Simplify the configuration of the travel-time interface homogeneous:
        Deprecated global configuration parameter -> new parameter, dropped
        '.profile':

        ```

        ttt.homogeneous.profile.[profile].[parameters]  -> ttt.homogeneous.[profile].[parameters]

        ```

    -   Add stdloc locator plugin which implements a new locator called StdLoc.
        It has been contributed by Luca Scarabello / ETH. The algorithms
        implemented in StdLoc are standard methods described in
        "Routine Data Processing in Earthquake Seismology" by Jens Havskov
        and Lars Ottemoller.

-   amplitudes
    -   Allow configuration of Wood-Anderson instrument parameters in amplitudes
        global section of module configuration.

        ```

        amplitudes.WoodAnderson.gain = ...
        amplitudes.WoodAnderson.T0 = ...
        amplitudes.WoodAnderson.h = ...

        ```

-   GUI
    -   Fix tooltip display of MapWidget under some circumstances
    -   Add View and Settings menus consistently to all GUIs.
-   scolv
    -   Show Pick.onset attribute (impulsive, emergent, ...) in the arrival table
        and in picker window. Allow editing/setting it in the picker.
    -   Preserve used attribute states when committing from picker
    -   Load associated picks of temporary origins
    -   Support small values in diagram widget
    -   Add residual to pick tooltip of arrival plot
    -   Add option to define origin comment profiles to populate
        arbitrary comments when committing an origin.
    -   Add option to define magnitude comment profiles to populate
        arbitrary comments when reviewing a network magnitude
    -   Make `olv.arrivalPlot.showUncertainties` configurable in scconfig
    -   Change picker behavior when hovering another component when pick mode
        is active: only the component of the zoom trace is changed and not the
        overall component. The old behavior can be restored with
        `picker.componentFollowsMouse = true`.
-   scart
    -   Allow to rename net, sta, loc, ch codes in dump and import modes,
        thanks to Luca Scarabello (SED/ETHZ).
    -   Unify `-t`, `-n`, `-c`, `--list`, `--nscl` options for Dump and Import
        mode, thanks to Luca Scarabello (SED/ETHZ).
    -   Add command-line option `--ignore` for ignoring empty records.
    -   Add command-line option `-o` for writing miniSEED records to file in
        import mode.
    -   Allow filtering records from files by time (`-t`) in import mode.
    -   Allow filtering records from files by stream lists (`--nslc`) in import
        mode.
    -   Report empty records whenever found.
    -   Print stream information whenever requested by `--print-streams`.
    -   Report errors even without verbose option (Luca Scarabello (SED/ETHZ))
    -   When using `--print-streams` option in import mode the data
        is written instead of just printing information. This has
        been fixed (Luca Scarabello (SED/ETHZ)) and can be deactivated with
        `--test`.
    -   Add summary for `--print-streams`.
    -   Update documentation.
-   scmssort
    -   Fix reading miniSEED from stdin which was not the default anymore due to
        recent code changes.
    -   Add command-line option `--ignore` for ignoring empty records.
    -   Report empty records whenever found.
    -   Support verbosity at different levels using `-v`, `-vv`, `-vvv`.
    -   Add command-line option `-o` for explicitely writing miniSEED records to
        file instead of stdout.
-   scsendjournal
    -   Add `-i` to read journal parameter data from file.
-   scbulletin
    -   Do not crash when reading origins with magnitudes but without
        corresponding picks.
    -   Guess missing arrival weight from use of measurements.
-   ql2sc
    -   Update filter documentation.
-   scautopick
    -   Fix segmentation fault if being used in playback mode without
        inventory
    -   Remove fixed noise margin of 60s for any picker which is optionally
        created for each detection, e.g., if configured with `picker = AIC`.
-   scmv
    -   Add tooltip to station layer with station annotation.
-   scrttv
    -   Update documentation.
    -   Show different colour scheme for picks and arrivals (associated with a
        non-rejected origin).
    -   Allow to collect picks to create a preliminary location which can be
        sent to the messaging as regular origin object.
    -   Add reload action which reloads data and picks at the current visible
        time range.
    -   Add action to switch to real-time with configured buffer size.
    -   Re-organize menus and actions.
    -   New option `--map-picks` allows to show picks on visible streams even
        when they were created on invisible streams, e.g., S picks created on
        horizontal components are shown verticals.
    -   Add `--input-file` to load an XML pick file at startup.
-   scmapcut
    -   Fix segmentation fault at exit if a tilestore plugin is used.
-   scqc
    -   Fix default configuration timeout value for Rms plugin from 60 back to 0
        reflecting the documented default value. A value greater than 0 results
        in warning messages such as "TimeOut specified, but no timeoutTask was
        defined for this QcPlugin".
-   scinv
    -   Add gain=0 check to documentation.
-   invextr
    -   Correct command-line help.
-   scwfparam
    -   Use organization configuration parameter for ShakeMap version >= 4
    -   Populate ShakeMap commtype attribute from bindings
    -   Allow to output any spectral values with ShakeMap version >= 4
-   LOCSAT
    -   Add Iw phase.
    -   Apply strict limit of 210 distance samples to travel time tables.
    -   Reduce memory consumption to the bare minimum required by the
        provided travel-time tables.
    -   Update documentation.
-   iLoc
    -   Fix crash in local travel-time computation and if local model is enabled
        but not configured.
    -   Make parameter `auxDir` and `MaxLocalTTDelta` configurable in scconfig.
    -   Fix reading `LocalVModel` and `DoNotRenamePhases` from configuration.
-   diskmon
    -   Improve Python3 support.
-   FDSN StationXML
    -   Fix generating of -nan values for clock drift caused by sample rates
        of 0.

## 5.3.0

```SC_API_VERSION 15.3.0```

-   trunk
    -   Fix reading `logging.syslog` from configuration file in any application.
    -   Fix JSON archive with respect to serialization of polymorphic objects
    -   Resolve all path variables defined with @ when reading configuration
        strings. This affects in particular the author configuration which now
        needs 6 @ characters for correct escaping, e.g. `@appname@@@@@@hostname`.
    -   Figuring out the three components of a sensor location or the vertical
        component of the sensor location from the inventory does not require the
        Stream.azimuth to be set if the dip is defined -90 or 90 degrees. This
        relaxes the requirement of a well defined inventory for vertical channels.
-   sccnv
    -   Add conversion from QuakeML to SCML documentation.
-   scrttv
    -   Allow configuration of stream decorations using scconfig.
    -   Allow `streams.codes` to contain stream group profiles, e.g.
        `streams.codes = GE.UGM..*, MyStreamsProfile`
-   GUI
    -   Add tooltips to all column headers of event list.
    -   Fix filter issue with transformed 3C traces
    -   Fix event and origin count in EventList if objects are removed
-   XML
    -   Improve performance in scml to quakeml XSLT parser (thanks to Anthony Carapetis)
-   apps
    -   Remove author settings from default configuration files.
-   scmssort
    -   Remove listed streams from input
    -   Update documentation
-   scinv
    -   Add nslc option for more compact output which is also compatible
        with e.g. scmssort or scart.
    -   Update documentation
-   invextr
    -   Add region filter
    -   Update documentation
-   scart
    -   Add `--print-streams` option
-   scconfig
    -   Allow renaming files in Inventory panel by right-click on module.
    -   Allow opening module log files in system panel by right-click on module.
-   scolv
    -   Add `-i` to load an XML file on start up
    -   Make ID column selectable in arrival table of Location tab for showing
        the pick ID.
    -   Allow copying cells in arrival table of Location tab.

## 5.2.2

-   scevtlog
    -   Fix segmentation fault on exit

## 5.2.1

-   Amplitudes ML*
    -   Fix bug which prevented `signalEnd`, `minSNR` and `maxDist` from being
        configurable

## 5.2.0

```SC_API_VERSION 15.2.0```

-   fdsnxml2inv
    -   Add support for "subject" attribute in FDSNXML::Comment
    -   Add support for instrument identifiers
-   GUI
    -   Allow theoretical arrivals with negative depth in picker/amplitude view
    -   Add support for GeoJSON to export of map drawings
    -   Fix FM event list loading with filters
    -   Fix segmentation fault in trace widget in combination with empty
        records
-   scalert
    -   Add more configurable constraints to scripts started up reception of
        picks (thanks to Luca Scarabello, ETH Zurich, for this contribution).
-   scautoloc
    -   Fix a bug occasionally resulting in two associated picks of the same
        station and phase.
-   scardac
    -   Support plugins for scanning other than miniSEED SDS archives.
-   scautopick
    -   Make phase hint configurable for primary picker.
-   scbulletin
    -   Add support for event and origin lists with options `-E` and `-O`.
-   scconfig
    -   Add used SeisComP version number to GUI header.
-   scchkcfg
    -   Increase verbosity
-   scevent
    -   Make eventID slot margin configurable (`eventIDLookupMargin`). The default
        value was 5 which meant that only 5 event slots in the future and 5 event
        slots in the past were checked for availability in case of eventID conflicts.
        This could lead to allocation errors in case of earthquake swarms. Now the
        number of slots to look back and to look ahead is determined based on the
        event association time window (+/- 30 minutes) by default.
-   scevtls
    -   Add option `--hours` for searching the database within given hours before
        now.
-   scolv
    -   Fix mapping of map station symbols and arrival table rows. This mapping
        was unfortunately out of sync in previous 5.x versions.
    -   Preset fixed depth and depth type if `olv.locator.presetFromOrigin` is enabled
-   scorgls
    -   Add command-line option `-D` for a custom delimiter.
-   scqcv
    -   Update default configuration parameters and description for evaluating
        score in QcOverview.
-   scqueryqc
    -   Use 1970-01-01 for default begin if begin is not set.
    -   Fix option `-i`.
-   travel-time interface
    -   Add interface 'homogeneous' for velocity models with just one P- and one
        S-wave velocity (thanks to Luca Scarabello, ETH Zurich, for this
        contribution).
-   XML
    -   Install 0.12 schema and XSLT files

## 5.1.1

-   The release did not contain the latest advertised changes of the main
    repository. This version does not introduce any new features or bugfixes.

## 5.1.0

```SC_API_VERSION 15.1.0```

-   scbulletin
    -   Add option `--fdsnws` for printing event parameters on just one line in
        FDSN event text format supporting to generate catalogs from event XML
        files.
    -   Correct output string of creation time from first origin time to event.
-   scdbstrip
    -   Fix reading `--days`.
    -   Add options `-E` and `-Q` as well as module configuration for limiting
        stripping to event parameters and waveforms quality control parameters,
        respectively.
-   scmssort
    -   Report duplicate records whenever found.
-   scquery
    -   Do not require a database when using `--showqueries`.
-   ql2sc
    -   Add publicID prefix white- and blacklist configuration as alternative
        to the already available agencyID filter.
    -   Add option to ignore object removals during import.
    -   Add more stable algorithm to synchronize the imported event with the
        target system. This reduces the likelihood of infinite loops (re-imports)
        on cross connected systems tremendously (note: it does not prevent that!).
-   scinv
    -   Add more tests to inventory check.
    -   Add command-line options for tolerances: `max-elevation-difference` and
        `max-sensor-depth` and corresponding module configuration parameters.
    -   Add a test matrix to documentation reporting tests and consequences.
-   FixedHypocenter
    -   Set uncertainties in location to 0 km if entered manually.
-   scrttv
    -   Show number of traces in tab header

## 5.0.1

-   trunk
    -   Fix bug in application which causes `processing.blacklist.agencies`
        and `processing.whitelist.agencies` to be switched.

## 5.0.0

```SC_API_VERSION 15.0.0```

With this version we drop Python 2 support for the maintained Python wrappers
as well as for all modules. Most of the modules are still Python 2 compatible
but we won't maintain that compatibility over the next versions and will only
support Python versions >= 3.3.

Furthermore the detection of the installed Linux distribution
(`seiscomp install-deps`) does not require `lsb_release` anymore. Instead we
check `/etc/os-release`. All RHEL based dependencies are now located in the
folder `rhel` instead of `centos`.

The database schema receives an update and will increase the schema version
to 0.12.

-   VS(SC), Virtual Seismologist for SeisComP has been removed from the SeisComP
    and is now available from a separate repository as an addon module. Read
    the section "Addon Modules" of the seiscomp documentation for the details.
-   fdsnws
    -   Fix broken unicode XML responses.
    -   Fix invalid request logging when HUP signal received.
-   scart
    -   New command-line parameter `--check` for new check mode checking
        miniSEED files in directories for out-of-order records.
    -   New command-line parameter `--with-filecheck` for checking generated
        miniSEED files for out-of-order records after writing them.
    -   New command-line parameter `--nslc` for filtering streams in dump mode
        by a list of streams.
-   scautopick
    -   When configuring `sendDetections = true` and `picker`, initial picks
        made by the trigger receive the evaluation status `rejected` allowing
        discrimination from picks by the re-picker. Use evaluation mode
        `automatic` for both.
    -   Add support for an additional processing stage called FX which means
        feature extraction and is applied on top of an existing pick. A
        first implementation ported from CTBTO/IDC's DFX code has been added
        to extract back azimuth and slowness for three-component stations.

        ```

        fx = DFX

        ```

-   scbulletin
    -   Filter events in XML files by event ID if provided with option `-E`.
-   scdbstrip
    -   Do no add a default number of days to time span if any other time value
        is given.
-   scevent
    -   evrc plugin provides more control options for setting and overwriting
        event types.
    -   Add option to populate Flinn-Engdahl region name event description.
-   scevtls
    -   Add option `-p` allowing to print the ID of the preferred origin along
        with the event ID.
-   scevtstreams
    -   New command-line parameter `--net-sta` for filtering streams by network
        and station codes.
-   scqcquery
    -   Removed module. It is replaced by new module scqueryqc.
-   scqueryqc
    -   Added as new module including HTML documentation for querying the data
        base for waveform quality control (QC) parameters.
    -   Allows filtering by QC parameter, stream and time.
-   scesv
    -   Add number of listed / loaded events in title of Events tab.
-   scmv
    -   Improve visibility of station annotations.
-   scolv
    -   Add pick uncertainty bars to residual plots in Location tab
    -   Add number of shown / loaded events in title of Events tab
    -   Allow showing station annotations in maps of Location tab
    -   Show time window of re-picker on traces after re-picking
    -   Add "Fix FM + Mw" button to fix the focal mechanism and the Mw
        with one click
    -   Show predicted phase arrival times in amplitude picker.
-   Magnitudes
    -   Add new magnitude type MLc - like ML with customization:
        -   Amplitude pre-filtering
        -   Optional Wood-Anderson instrument simulation
        -   Configurable scaling for input unit conversion
        -   Parametric calibration, optional non-parametric
        -   Optional regionalization of calibration
        -   Configurable distance measure.
    -   ML, MLv, MLc: logA0 parameters take the new value format:
        dist1:correction1,dist2:correction2,...
    -   Add ability to configure magnitudes with region-dependent
        parameters in global module configuration.
    -   Add amplitude pre-filtering to ML, MLv and MLc
-   LOCSAT
    -   Add global configuration parameters for using backazimuth and slowness,
        `LOCSAT.usePickBackazimuth` and `LOCSAT.usePickSlowness`.
-   FixedHypocenter
    -   Allow adjusting the hypocenter coordinates interactively in the locator
        settings of scolv.
-   hypo71
    -   Do not crash when Hypo71 cannot compute the arrival time for a given
        phaseHint.
-   GUI
    -   Use triangles as station symbols on all maps.
    -   Allow configuration of precision of origin time.
    -   Add to events list interactive filtering of events inside or outside
        defined regions.
    -   Clean up event list and event edit parameters in global configuration.
        A warning is printed when using deprecated parameters.
        Deprecated global configuration parameter -> new parameter:

        ```

        eventlist.customColumn                 -> eventlist.customColumn.name
        eventlist.regions                      -> eventlist.filter.regions.profiles
        eventlist.region.$name.name            -> eventlist.filter.regions.region.$name.name
        eventlist.region.$name.rect            -> eventlist.filter.regions.region.$name.rect

        eventedit.customColumn                 -> eventedit.origin.customColumn.name
        eventedit.customColumn.default         -> eventedit.origin.customColumn.default
        eventedit.customColumn.originCommentID -> eventedit.origin.customColumn.originCommentID
        eventedit.customColumn.pos             -> eventedit.origin.customColumn.pos
        eventedit.customColumn.colors          -> eventedit.origin.customColumn.colors

        ```
    -   Add support for event list filters based on polygons defined in either
        the fep or bna/geojson directories.

        ```

        eventlist.filter.regions.region.Test.poly = "my polygon"

        ```

-   trunk
    -   Remove application configuration support for `recordstream.service` and
        `recordstream.source` which has been completely replaced with
        `recordstream`.
    -   Remove application configuration support for `database.type` and
        `database.parameters` which has been completely replaced with
        `database`.
    -   Add event certainties "felt", "damaging" in line with IASPEI event type
        leading character.
    -   Add non-QuakeML event types "calving", "frost quake", "tremor pulse",
        "submarine landslide", "rocket launch", "rocket", "rocket impact",
        "artillery strike", "bomb detonation", "moving aircraft",
        "atmospheric meteor explosion".
    -   Add new routing RecordStream which allows to route specific network,
        station, location or channel codes to fixed proxy streams (thanks to
        Luca Scarabello / ETH for this contribution)
    -   Add usage and examples to command-line help for many Python utilities.
    -   Update Flinn-Engdahl region names to match Wikipedia.

-   seedlink
    -   Add GFZ meteo protocol support (serial_plugin).
    -   Add GDRT (GFZ Displacement Real-Time) protocol support (gdrt_plugin).
    -   Fix using invalid memory with script arguments (serial_plugin, miscScript).
    -   Check for invalid message (serial_plugin, Vaisala ASCII protocol).
    -   Improve seisplotjs compatibility by adding Sec-WebSocket-Protocol header.

## 4.10.1

-   trunk
    -   Fix reading `logging.syslog` from configuration file in any application.
        This is a backport from version 5 and is not fixed in version <= 5.2.2.

## 4.10.0

**IMPORTANT**: Please check if your are affected by the bug concerning the scmaster
               configuration (see below).

-   system
    -   Change Linux distribution detection which does not require the presence
        of `lsb_release` anymore. Instead it looks in `/etc/os-release` which is
        way more portable. Furthermore the RHEL based distribution directories
        have been renamed from `centos` to `rhel`.
    -   Count started/stopped modules correctly.
-   scolv
    -   Fix lat/lon order of modify origin dialog opened from zoomtrace of
        the picker.
-   scmaster
    -   Fix saving location of the generated configuration file with
        `seiscomp setup`. Due to a bug the file was generated in
        `~/.seiscomp/scmaster.cfg` whereas it should have been generated in
        `etc/scmaster.cfg`. As this is fixed now, please remove
        `~/.seiscomp/scmaster.cfg` if you were affected by the bug otherwise
        this old configuration will take precedence and new configurations will
        not have any effect. This bug has been introduced with version 4.9.0.

## 4.9.3

-   trunk
    -   Fix default messaging URL from `localhost/productive` to
        `localhost/production`.

## 4.9.2

-   scolv
    -   Fix magnitude tab header update if the represented magnitude updates.
        It prints the current station magnitude counts rather than "0/0".
-   scmaster
    -   Get rid of distutils in setup script
-   scqcv
    -   Allow unordered stream list
-   screloc
    -   Optionally keep track of the triggering origin ID of a relocation storing
        it as comment in the relocated origin.

## 4.9.1

-   scmaster
    -   Fix setup stage if a database port has been specified explicitly

## 4.9.0

-   Documentation
    -   Use a single BibTex file and a References section for most external
        references
-   Magnitudes
    -   Mwp: Fix correction for radiation pattern. The change systematically
        reduces Mwp by 0.28
-   scquery
    -   Add command-line option `--print-column-name` for printing column names
        as a header of the output
    -   Add option `--delimiter` for defining the field delimiter
-   scolv
    -   Select locator type and profile from loaded origin if possible and if
        enabled with option `olv.locator.presetFromOrigin` (default: false)
-   scdbstrip
    -   Fix compatibility with latest PostgreSQL versions. Thanks to
        Luca Scarabello for the fix.
-   trunk
    -   Fix crash if a spatial map layer has no configured legend items but
        wants to show a legend

## 4.8.4

-   scautoloc
    -   Fix picklog configuration.

## 4.8.3

-   seiscomp shell
    -   Remove unimplemented "add" and "edit" commands
-   seiscomp setup
    -   In newer versions (at least >=13) of PostgreSQL, some of the commands
        that are run to initiate the seiscomp database need to be run as the
        database owner. Thanks to Morten Sickel for fixing it.
-   Documentation
    -   Fix Datamodel diagrams
    -   Add object cross references
-   trunk
    -   Fix XML encoding issue with text in CDATA, e.g. `Pick.phaseHint`. This
        only affects strings which contain special XML characters such as
        ampersand.
    -   Report correct module name with messaging for Python applications.
        Previous versions only reported `python` or `python3.8`.
-   scsohlog
    -   Port to Python3.
-   sh2proc
    -   Port to Python3.

## 4.8.2

-   scart
    -   Fix date in error output.

## 4.8.1

-   fdsnws
    -   Fix return of empty event publicID in event service when a
        PostgreSQL database is being used.

## 4.8.0

```SC_API_VERSION 14.4.0```

-   scolv
    -   Change text "(Un)fix" buttons to be more explicit
        -   Unfix -> Unfix type
        -   Fix -> Fix FM
        -   Fix Mw -> Fix Mw type
    -   Use configured magnitude digits to display Mw magnitude value.
    -   Only enable creation of artificial origin in zoom trace if picking
        is disabled.
    -   Fix committing of manual amplitudes in the amplitude picker.
-   scmag
    -   Fix bug that caused multiple occurrences of magnitudes of the same type
        when a new set of manually computed amplitudes has been received.
-   trunk
    -   Fix segmentation fault when reading malformed GeoJSON features.
-   scorgls
    -   Add option to filter for author (thanks to Fred Massin / ETHZ).
-   scmssort
    -   Fix error when two or more files are passed.
-   seedlink
    -   Fix typo in setup script.
    -   Add misc plugin.

## 4.7.3

-   trunk
    -   Fix MYSQL database setup script to create ro and rw user accounts
        correctly.

## 4.7.2

-   trunk
    -   Update changelog.
    -   Fix `seiscomp setup trunk` with respect to database initialization.
-   scart
    -   Do not require archive directory when writing records to stdout.
-   iLoc
    -   Allow configuration of local models.
    -   Add comprehensive documentation on iLoc and integration / configuration
        in SeisComP.

## 4.7.1

-   trunk
    -   Fix test compilation for some distributions.
    -   Update changelog.

## 4.7.0

```SC_API_VERSION 14.3.0```

-   Documentation
    -   Update SDK Python examples.
-   seiscomp
    -   Add `--wait` parameter to set the timeout when acquiring
        the seiscomp lock.
    -   Add dialog for removing obsolete configuration after
        removing alias modules.
    -   Add support for additional host environment which is sourced from
        `$SEISCOMP_ROOT/etc/env/$(hostname)` if present.
-   trunk
    -   Add HTTP proxy support for FDSNWS recordstream. `http_proxy`,
        `https_proxy` and `no_proxy` environment are being read and
        evaluated. Only proxy servers available with http are supported
        currently.
    -   Add new geo feature directory  `@DATADIR@/spatial/vector` or
        `@CONFIGDIR@/spatial/vector`. Load  BNA files from new geo
        feature directory. The old BNA directories are still
        supported but cause a warning which is logged.
    -   Add support for GeoJSON files (*.geojson) in the new geo
        feature directory.
    -   Add data scheme version information to output when starting
        a module with the option `-V`.
    -   Add MEDIAN() filter.
-   scolv
    -   Fix display of tooltips in origin map and magnitude map.
    -   Fix loading configured streams from either scolv or global
        bindings instead of the first bindings found.
    -   Allow modifying origins and creating artificial origins on zoom trace
        in picker window.
-   scquery
    -   Add `--print-header` option for generating information on the query as a
        header of the output.
    -   Add examples for PostgreSQL.
-   GUI
    -   Add azimuthal gap column to event list which is initially hidden. To
        activate it, add `AzGap"` to `eventlist.visibleColumns`.
    -   Add units to columns of tables: Events, Events, Magnitudes
    -   Remove number of origins column in event list if origins should not be
        listed.
    -   Correct issue with magnitude view map which does not show symbols
        for stations which have a magnitude but no arrival.
-   scesv
    -   Add azimuthal gap to hypocenter panel
-   scqcv
    -   Make many configuration parameters available in scconfig and
        documentation.
-   scautoloc
    -   Disable pick logging by default to optimize disk space consumption.
        Can be enabled by new option `autoloc.pickLogEnable`.
    -   Added documentation of parameters.
    -   Send a journal message when setting the origin evaluation status.
    -   Add IM network to default `station.conf`.
-   iLoc
    -   Update iLoc code to version 3.3
-   scdispatch
    -   Add command-line option `-e` as a wrapper for removing the EVENT group
        from routing table.

## 4.6.1

-   scolv
    -   Add number of used / unused station magnitudes to Magnitudes tab
        (missing from 4.6.0).

## 4.6.0

-   Dependencies
    -   Change Debian 10 dependencies to Python3 and Qt5.
-   scevent
    -   Use application name for processing-info log.
    -   Add new journal action EvRefresh: Select the preferred origin, the preferred
        magnitude, update the region, call processors loaded with plugins.
-   scmssort
    -   Add new `--list` option to filter miniSEED data by stream lists.
    -   Add some statistics to stderr output in verbosity mode.
-   scart
    -   Do not crash when requesting data for non-existing networks from SDS
        archive.
    -   Add error output when attempting retrieve non-existing data from SDS
        archive.
-   GUI
    -   Add number of origins per event to event list.
    -   Add copy cell operation to context menu to all tables in event editor.
-   scmv
    -   Report erroneous configuration of `stations.groundMotionFilter` and stop
        smoothly.
-   scolv
    -   Add number of used / unused station magnitudes to Magnitudes tab.
-   scheli
    -   Allow scaling of traces per maximum row amplitude.
-   trunk
    -   Add support for permanent redirects to fdsnws RecordStream.
    -   Fix MiniSEED reader for records without blockette 1000 and
        for records with blockette 1000 at an offset beyond the
        first 128 bytes.
-   seiscomp
    -   Create aliases even if some links already exist.
    -   List remaining configuration files after removing aliases.
    -   Support requesting status of enabled and of started modules.
    -   Support requesting list of started modules.
-   scconfig
    -   Add search for parameters in bindings panel: Ctrl + f
-   sccnv
    -   Include moment tensor derived origins into output document for
        QuakeML 1.2
-   scxmldump
    -   Add `-J`, `--journal` option allowing to export the journal

## 4.5.0

```SC_API_VERSION 14.2.0```

-   Magnitudes
    -   mb and mB: add configurable distance ranges in global bindings
    -   ML, MLv, MLh, md, MLr, Ms_20: unify the configuration in the magnitudes and
        amplitudes sections of global bindings. The number of magnitude types has
        grown over time and each magnitude had its own flavor of configuration.
        This made configurations increasingly difficult. By this change the
        configuration becomes homogeneous and easier. The corresponding parameters
        are deprecated and must be replaced by new ones either pre-pending
        `magnitudes.` or `amplitudes.` to the respective parameter.
        Warnings will be written to module logs if deprecated values are found.
    -   deprecated bindings parameter values -> new values:

        ```
        MLh.maxavg            -> amplitudes.MLh.params
        MLh.ClippingThreshold -> amplitudes.MLh.ClippingThreshold
        MLh.params            -> magnitudes.MLh.params

        md.maxavg             -> magnitudes.md.seismo
        md.taper              -> magnitudes.md.taper
        md.signal_length      -> magnitudes.md.signal_length
        md.butterworth        -> magnitudes.md.butterworth
        md.depthmax           -> magnitudes.md.depthmax
        md.deltamax           -> magnitudes.md.deltamax
        md.snrmin             -> magnitudes.md.snrmin
        md.mdmax              -> magnitudes.md.mdmax
        md.fma                -> magnitudes.md.fma
        md.fmb                -> magnitudes.md.fmb
        md.fmd                -> magnitudes.md.fmd
        md.fmf                -> magnitudes.md.fmf
        md.fmz                -> magnitudes.md.fmz
        md.linearcorrection   -> magnitudes.md.linearcorrection
        md.offset             -> magnitudes.md.offset
        md.stacor             -> magnitudes.md.stacor

        MLr.maxavg            ->  magnitudes.MLr.params

        Ms_20.lowerPeriod     ->  magnitudes.Ms_20.lowerPeriod
        Ms_20.upperPeriod     ->  magnitudes.Ms_20.upperPeriod
        Ms_20.minDist         ->  magnitudes.Ms_20.minDist
        Ms_20.maxDist         ->  magnitudes.Ms_20.maxDist
        Ms_20.maxDepth        ->  magnitudes.Ms_20.maxDepth

        MLv.logA0             ->  magnitudes.MLv.logA0
        MLv.maxDistanceKm     ->  magnitudes.MLv.maxDistanceKm

        ML.logA0              ->  magnitudes.ML.logA0
        ML.maxDistanceKm      ->  magnitudes.ML.maxDistanceKm
        ```

-   scinv
    -   Allow a configurable distance between station and location coordinate
        when calling scinv check
    -   Test existence of stations, locations and streams when calling scinv check
-   trunk
    -   Add CAPS RecordStream implementation with service "caps" and "capss".
        The later establishes an SSL connection.
    -   Fix crash of distance computation if distance is close to zero
    -   Add RecordStream to retrieve data from a CAPS server, e.g. `caps://localhost`
    -   Set Ms_20 minimum distance to 20 degree
    -   Fix SQLite3 database schema
-   GUI
    -   Make eventedit columns of origin and fm tables configurable

        ```
        eventedit.origin.visibleColumns = Phases, Lat, Lon, Depth, DType, RMS,\
                                          Stat, Method, Agency, Author, Region
        eventedit.fm.visibleColumns = Depth, M, Count, Misfit, STDR, Azi.\
                                      Gap(°), Stat, DC(%), CLVD(%), ISO(%),\
                                      S1(°), D1(°), R1(°), S2(°), D2(°), R2(°),\
                                      Agency, Author
        ```

-   scbulletin
    -   Allow to flag depth as fixed (thanks to Anthony Carapetis)

## 4.4.0

-   hypo71
    -   Redirect locator output to SeisComP info output instead of stdout
-   seiscomp
    -   Fix inventory, trunk and access setup file to get the
        configured local scmaster connection correctly especially
        with encrypted connections.
-   GUI
    -   Add config support for color names according to
        <https://www.w3.org/TR/SVG11/types.html#ColorKeywords>, e.g.
       `scheme.colors.records.foreground = blue`
-   scrttv
    -   Add `streams.sort.mode` to set up the initial sort mode
    -   Add grouping of streams for sorting and coloring

## 4.3.0

-   scheli
    -   Add configuration parameters to description XML allowing configuration in
        scconfig
-   scrttv
    -   Adjust default filter to filter below the Nyquist frequency of most BH?
        streams
    -   Add default values for streams configurations
-   scautoloc
    -   Adjust configuration and parameters. The legacy parameters can still be used
        but an error message will be printed:
        -   Added parameters to description:

            ```
            buffer.originKeep
            autoloc.useManualPicks
            autoloc.adoptManualDepth
            autoloc.tryDefaultDepth
            autoloc.stationLocations
            ```

        -   Renamed parameters (old -> new):

            ```
            autoloc.maxAge          -> buffer.pickKeep
            autoloc.cleanupInterval -> buffer.cleanupInterval
            autoloc.locator.profile -> locator.profile
            ```

        -   Removed parameters from description:

            ```
            autoloc.wakeupInterval
            ```

-   slarchive
    -   Allow creation of aliases
-   scmag
    -   Add medianTrimmedMean average method
    -   Remove internally cached objects if an objects has been removed via
        messaging.
-   scolv
    -   Add median trimmed mean to magnitude average method
    -   Sort event types alphabetically and status by priority
-   scart
    -   Fix loading of plugins

## 4.2.1

-   Documentation
    -   Update installation and database procedures
-   Event list in GUIs
    -   Add RMS column by default
-   scolv
    -   Relabel strike/dip/rake columns in focal mechanism table
        and resize content after loading
-   scolv
    -   Relabel strike/dip/rake columns in focal mechanism table
        and resize content after loading
-   evrc plugin
    -   Fix reading origin which have no depth
    -   Fix setting no event type for region `world`

## 4.2.0

-   scalert
    -   Add option to listen to picks
    -   Fix configuration of agency filter
-   scevent
    -   Sort configuration of event association parameters by topic
-   scolv
    -   Expose picker phase profiles to scconfig
    -   Adjust description of uncertainty profiles
-   fdsnxml2inv
    -   Fix conversion of polynomial responses with respect to
        `approximationType`.
-   scolv
    -   Reorder FM tab columns and allow switching visibility state

## 4.1.2

-   Processing
    -   Fix crashing of processing modules such as scautopick if filter
        parameters are out of range

## 4.1.1

-   scmaster
    -   Fix reading the default configuration file in update-config
-   ew2sc
    -   Correct module name in description. E.g. scconfig has still displayed it
        as `ew2sc3`.
-   GUI
    -   Add nodal planes and some more quality parameters to event edit focal
        mechanism table
    -   Fix setting the depth type in the origin locator panel

## 4.1.0

```SC_API_VERSION 14.1.0```

-   scmaster
    -   Add IMPORT_GROUP to default group set
-   screloc
    -   Add option to allow processing of origins with mode MANUAL in daemon mode
    -   When using `--ep` playbacks with origins defined by `-O`, then the
        processing is limited to the defined origins.
-   scevent
    -   Update event agencyID and author on event update if it has
        changed. This is important if scevent has been reconfigured
        with a different agencyID or author.
-   trunk
    -   The application class resets its locale to the initial
        state at exit. Not doing so could have caused encoding
        errors with init scripts
    -   Add fixed hypocenter locator
    -   Add external locator plugin (locext)
    -   Fix  units `s` and `h` for options `slinkMax`|`rtMax`|`1stMax` of
        combined RecordStream.
    -   Fix LOCSAT travel time computation for phases which do not provide
        a table file or with zero depth layers. Sometimes LOCSAT produced
        fake travel times for non existing phases after switching tables.
-   scevtstreams
    -   Add `--fdsnws` command line option to export list of
        channels in FDSNWS dataselect POST format
-   GUI
    -   Add option to define symbol images for layer points defined in
        either BNA or FEP
-   seedlink
    -   Fix parsing of global `backfill_buffer` variable. Up to this
        fix the variable was always considered out of bounds and apart from using
        backfill buffer settings in the bindings the global value had no effect.
-   scolv
    -   Fixed several segmentation faults in combination with offline
        mode
    -   Add origin location method column to event origin table
    -   Add shortcuts (Ctrl+pgdown, Ctrl+pgup) to select the previous and
        next event of the event list from within the locator view

## 4.0.4

-   trunk
    -   Fix ML/MLv default magnitude calibration
-   GUI
    -   Quit application if an error occurred during initialization
        and if the setup dialog is cancelled or closed by hitting
        the X icon
    -   Also accept `TP` for parameter `eventlist.visibleColumns`
        but print a warning
-   scmm
    -   Fix client disconnect handling
-   scimport
    -   Log error message if parameter `msggroups` is not defined

## 4.0.3

-   slmod
    -   Fix Python2 support
-   scolv
    -   Add origin depth type to event list and origins list
-   base
    -   Fix bug with decimation record stream which caused that
        just a subset of input data was forwarded to the client
    -   Populate SNR values of Ms(BB) and ML amplitudes
-   GUI
    -   Replace splash screen with latest logo and render text flat
    -   Rename item `TP` to `MType` of parameter
        `eventlist.visibleColumns`

## 4.0.2

-   scautoloc
    -   Correct station.conf
-   trunk
    -   Add ML/MLv magnitude calibration at 100 km
-   dlsv2inv
    -   Fix crash for debug builds if a token is empty,
        e.g. empty end time

## 4.0.1

-   LOCSAT
    -   Allow to override the tables directory with the environment
        variable `SEISCOMP_LOCSAT_TABLE_DIR`
-   scconfig
    -   Add application icon
-   scolv
    -   Fix bug when a magnitude is recalculated with a subset of
        station magnitudes
-   fdsnws
    -   Parse query filter parameters strictly. Thanks to Daniel
        Armbruster for providing the patch.

## 4.0.0

```SC_API_VERSION 14.0.0```

This is the initial release of SeisComP under a new license and with a new
versioning scheme. Instead of using a release name and a time based version
tag semantic versioning is now being used with a sequence of three digits:
Major.Minor.Patch. The following rules apply for assigning a new digit:

-   Major: Libraries introduce binary incompatible changes or there are very
    significant application changes which justify a major version bump.
-   Minor: Libraries add new functionality and methods but binary
    compatibility within the same major release is still maintained
    with application built against a lower minor version. Significant
    application changes can also justify a minor version bump.
-   Patch: No changes in functionality but error corrections of existing
    codes.

Breaking changes:

-   Spread has been replaced as messaging system with our own implementation
    of a messaging broker. That means that connections between SeisComP3 and
    SeisComP >= 4.0.0 are not possible until a driver has been developed
    which implements Spread in SeisComP or scmp in SeisComP3.
-   Qt5 and Python3 are now supported preferred.
-   The SeisComP Python packages have been renamed to `seiscomp` but a
    compatibility layer for `seiscomp3` has been added.
-   Arclink is no longer supported and has been removed completely.
-   arclinkproxy has been removed as well and is superseded by scwfas.
-   The installation directory is now `seiscomp` and not `seiscomp3`.
-   The user configuration directory is now `.seiscomp` and not `.seiscomp3`.
-   C++ compilation requires a compiler that supports at least the C++11
    standard.

