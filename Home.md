# Starfield Papyrus Scripts Master List

## Table Of Contents
- [Starfield Papyrus Scripts Master List](#starfield-papyrus-scripts-master-list)
    - [Table Of Contents](#table-of-contents)
- [Details](#details)
    - [Script: Debug](#script-debug)
        - [Function: AutomatedTestLogDebug](#function-automatedtestlogdebug)
        - [Function: AutomatedTestLogError](#function-automatedtestlogerror)
        - [Function: AutomatedTestLogProgress](#function-automatedtestlogprogress)
        - [Function: CenterOnCell](#function-centeroncell)
        - [Function: CenterOnCellAndWait](#function-centeroncellandwait)
        - [Function: PlayerMoveToAndWait](#function-playermovetoandwait)
        - [Function: CloseUserLog](#function-closeuserlog)
        - [Function: DBSendPlayerPosition](#function-dbsendplayerposition)
        - [Function: DumpAliasData](#function-dumpaliasdata)
        - [Function: DumpEventRegistrations](#function-dumpeventregistrations)
        - [Function: EnableAI](#function-enableai)
        - [Function: EnableCollisions](#function-enablecollisions)
        - [Function: EnableDetection](#function-enabledetection)
        - [Function: EnableMenus](#function-enablemenus)
        - [Function: ExecuteConsole](#function-executeconsole)
        - [Function: GetConfigName](#function-getconfigname)
        - [Function: GetPlatformName](#function-getplatformname)
        - [Function: GetVersionNumber](#function-getversionnumber)
        - [Function: MessageBox](#function-messagebox)
        - [Function: Notification](#function-notification)
        - [Function: OpenUserLog](#function-openuserlog)
        - [Function: QuitGame](#function-quitgame)
        - [Function: SetGodMode](#function-setgodmode)
        - [Function: ShowRefPosition](#function-showrefposition)
        - [Function: StartScriptProfiling](#function-startscriptprofiling)
        - [Function: StartStackProfiling](#function-startstackprofiling)
        - [Function: StartStackRootProfiling](#function-startstackrootprofiling)
        - [Function: StopScriptProfiling](#function-stopscriptprofiling)
        - [Function: StopStackProfiling](#function-stopstackprofiling)
        - [Function: StopStackRootProfiling](#function-stopstackrootprofiling)
        - [Function: Trace](#function-trace)
        - [Function: TraceFunction](#function-tracefunction)
        - [Function: TraceStack](#function-tracestack)
        - [Function: TraceUser](#function-traceuser)
        - [Function: TraceConditionalGlobal](#function-traceconditionalglobal)
        - [Function: TraceConditional](#function-traceconditional)
        - [Function: TraceAndBox](#function-traceandbox)
        - [Function: TraceSelf](#function-traceself)
        - [Function: TraceLog](#function-tracelog)
    - [Script: Game](#script-game)
        - [Function: Function: AddAchievement](#function-function-addachievement)
        - [Function: AddToAvailableCrew](#function-addtoavailablecrew)
        - [Function: AddPerkPoints](#function-addperkpoints)
        - [Function: AddPlayerOwnedShip](#function-addplayerownedship)
        - [Function: AdvanceSkill](#function-advanceskill)
        - [Function: AreHostileActorsNear](#function-arehostileactorsnear)
        - [Function: ClearPrison](#function-clearprison)
        - [Function: ClearTempEffects](#function-cleartempeffects)
        - [Function: Error](#function-error)
        - [Function: FadeOutGame](#function-fadeoutgame)
        - [Function: FastTravel](#function-fasttravel)
        - [Function: FindClosestReferenceOfType](#function-findclosestreferenceoftype)
        - [Function: FindRandomReferenceOfType](#function-findrandomreferenceoftype)
        - [Function: FindClosestReferenceOfAnyTypeInList](#function-findclosestreferenceofanytypeinlist)
        - [Function: FindRandomReferenceOfAnyTypeInList](#function-findrandomreferenceofanytypeinlist)
        - [Function: FindClosestReferenceOfTypeFromRef](#function-findclosestreferenceoftypefromref)
        - [Function: FindRandomReferenceOfTypeFromRef](#function-findrandomreferenceoftypefromref)
        - [Function: FindClosestReferenceOfAnyTypeInListFromRef](#function-findclosestreferenceofanytypeinlistfromref)
        - [Function: FindRandomReferenceOfAnyTypeInListFromRef](#function-findrandomreferenceofanytypeinlistfromref)
        - [Function: FindClosestActor](#function-findclosestactor)
        - [Function: FindClosestLivingActor](#function-findclosestlivingactor)
        - [Function: FindRandomActor](#function-findrandomactor)
        - [Function: FindRandomLivingActor](#function-findrandomlivingactor)
        - [Function: FindClosestActorFromRef](#function-findclosestactorfromref)
        - [Function: FindClosestLivingActorFromRef](#function-findclosestlivingactorfromref)
        - [Function: FindRandomActorFromRef](#function-findrandomactorfromref)
        - [Function: FindRandomLivingActorFromRef](#function-findrandomlivingactorfromref)
        - [Function: ForceDisableSSRDirLight](#function-forcedisablessrdirlight)
        - [Function: ForceThirdPerson](#function-forcethirdperson)
        - [Function: ForceFirstPerson](#function-forcefirstperson)
        - [Function: GetXPForLevel](#function-getxpforlevel)
        - [Function: ShowFirstPersonGeometry](#function-showfirstpersongeometry)
        - [Function: ShowAllMapMarkers](#function-showallmapmarkers)
        - [Function: GameplayAutomatedTestComplete](#function-gameplayautomatedtestcomplete)
        - [Function: GetAggressionAV](#function-getaggressionav)
        - [Function: GetAgilityAV](#function-getagilityav)
        - [Function: GetAllLocations](#function-getalllocations)
        - [Function: GetMatchingLocations](#function-getmatchinglocations)
        - [Function: GetMatchingLocation](#function-getmatchinglocation)
        - [Function: GetCameraHeadingAngle](#function-getcameraheadingangle)
        - [Function: GetCaps](#function-getcaps)
        - [Function: GetCredits](#function-getcredits)
        - [Function: GetCharismaAV](#function-getcharismaav)
        - [Function: GetConfidenceAV](#function-getconfidenceav)
        - [Function: GetDieRoll](#function-getdieroll)
        - [Function: GetDieRollSuccess](#function-getdierollsuccess)
        - [Function: GetDifficulty](#function-getdifficulty)
        - [Function: GetEnduranceAV](#function-getenduranceav)
        - [Function: GetForm](#function-getform)
        - [Function: GetFormFromFile](#function-getformfromfile)
        - [Function: GetGameSettingFloat](#function-getgamesettingfloat)
        - [Function: GetGameSettingInt](#function-getgamesettingint)
        - [Function: GetGameSettingString](#function-getgamesettingstring)
        - [Function: GetGameSettingUInt](#function-getgamesettinguint)
        - [Function: GetGameSettingBool](#function-getgamesettingbool)
        - [Function: GetHealthAV](#function-gethealthav)
        - [Function: GetIntelligenceAV](#function-getintelligenceav)
        - [Function: GetLuckAV](#function-getluckav)
        - [Function: GetInvulnerableAV](#function-getinvulnerableav)
        - [Function: GetPerceptionAV](#function-getperceptionav)
        - [Function: GetPlayer](#function-getplayer)
        - [Function: GetPlayerActiveQuests](#function-getplayeractivequests)
        - [Function: GetPlayerActiveDialogueUnsaidInfo](#function-getplayeractivedialogueunsaidinfo)
        - [Function: GetPlayerFollowers](#function-getplayerfollowers)
        - [Function: GetPlayerLevel](#function-getplayerlevel)
        - [Function: GetPlayerGrabbedRef](#function-getplayergrabbedref)
        - [Function: GetPlayerRadioFrequency](#function-getplayerradiofrequency)
        - [Function: GetPlayersLastRiddenHorse](#function-getplayerslastriddenhorse)
        - [Function: GetRealHoursPassed](#function-getrealhourspassed)
        - [Function: GetSuspiciousAV](#function-getsuspiciousav)
        - [Function: GetStrengthAV](#function-getstrengthav)
        - [Function: GivePlayerCaps](#function-giveplayercaps)
        - [Function: HideContrabandScanWarning](#function-hidecontrabandscanwarning)
        - [Function: HideHudMenus](#function-hidehudmenus)
        - [Function: RemovePlayerCaps](#function-removeplayercaps)
        - [Function: IncrementSkill](#function-incrementskill)
        - [Function: IncrementStat](#function-incrementstat)
        - [Function: IsActivateControlsEnabled](#function-isactivatecontrolsenabled)
        - [Function: IsAutomatedTestControllingPlayerInProgress](#function-isautomatedtestcontrollingplayerinprogress)
        - [Function: IsVATSControlsEnabled](#function-isvatscontrolsenabled)
        - [Function: IsVATSPlaybackActive](#function-isvatsplaybackactive)
        - [Function: IsCamSwitchControlsEnabled](#function-iscamswitchcontrolsenabled)
        - [Function: IsFarTravelControlsEnabled](#function-isfartravelcontrolsenabled)
        - [Function: IsFastTravelControlsEnabled](#function-isfasttravelcontrolsenabled)
        - [Function: IsFastTravelEnabled](#function-isfasttravelenabled)
        - [Function: IsFavoritesControlsEnabled](#function-isfavoritescontrolsenabled)
        - [Function: IsGravJumpControlsEnabled](#function-isgravjumpcontrolsenabled)
        - [Function: IsGuardPursuingPlayer](#function-isguardpursuingplayer)
        - [Function: IsTakeoffControlsEnabled](#function-istakeoffcontrolsenabled)
        - [Function: IsFightingControlsEnabled](#function-isfightingcontrolsenabled)
        - [Function: IsJournalControlsEnabled](#function-isjournalcontrolsenabled)
        - [Function: IsJumpingControlsEnabled](#function-isjumpingcontrolsenabled)
        - [Function: IsLookingControlsEnabled](#function-islookingcontrolsenabled)
        - [Function: IsMenuControlsEnabled](#function-ismenucontrolsenabled)
        - [Function: IsMovementControlsEnabled](#function-ismovementcontrolsenabled)
        - [Function: IsPluginInstalled](#function-isplugininstalled)
        - [Function: IsPlayerInDialogue](#function-isplayerindialogue)
        - [Function: IsPlayerInMessageBox](#function-isplayerinmessagebox)
        - [Function: IsPlayerInRadioRange](#function-isplayerinradiorange)
        - [Function: IsPlayerListening](#function-isplayerlistening)
        - [Function: IsPlayerLoitering](#function-isplayerloitering)
        - [Function: IsPlayerSpaceshipOwner](#function-isplayerspaceshipowner)
        - [Function: IsPlayerRadioOn](#function-isplayerradioon)
        - [Function: IsResearchComplete](#function-isresearchcomplete)
        - [Function: IsSneakingControlsEnabled](#function-issneakingcontrolsenabled)
        - [Function: PassTime](#function-passtime)
        - [Function: PlayBink](#function-playbink)
        - [Function: PlayBinkNoWait](#function-playbinknowait)
        - [Function: PrecacheCharGen](#function-precachechargen)
        - [Function: PrecacheCharGenClear](#function-precachechargenclear)
        - [Function: PopPlayerTo](#function-popplayerto)
        - [Function: QueryStat](#function-querystat)
        - [Function: QuitToMainMenu](#function-quittomainmenu)
        - [Function: RemoveFromAvailableCrew](#function-removefromavailablecrew)
        - [Function: RemovePlayerOwnedShip](#function-removeplayerownedship)
        - [Function: RequestAutoSave](#function-requestautosave)
        - [Function: RequestDialogueSkip](#function-requestdialogueskip)
        - [Function: RequestDialogueExit](#function-requestdialogueexit)
        - [Function: RequestDialogueSelect](#function-requestdialogueselect)
        - [Function: RequestGameplayBotState](#function-requestgameplaybotstate)
        - [Function: RequestMessageBoxSelect](#function-requestmessageboxselect)
        - [Function: RequestHUDRolloverRefresh](#function-requesthudrolloverrefresh)
        - [Function: RequestModel](#function-requestmodel)
        - [Function: RequestSave](#function-requestsave)
        - [Function: RequestSaveByName](#function-requestsavebyname)
        - [Function: CreateStarbornGame](#function-createstarborngame)
        - [Function: RewardPlayerXP](#function-rewardplayerxp)
        - [Function: ServeTime](#function-servetime)
        - [Function: SetCameraTarget](#function-setcameratarget)
        - [Function: SetCharGenHUDMode](#function-setchargenhudmode)
        - [Function: SetHandscannerDistortionLevel](#function-sethandscannerdistortionlevel)
        - [Function: SetInChargen](#function-setinchargen)
        - [Function: SetPlayerAIDriven](#function-setplayeraidriven)
        - [Function: SetPlayerOnElevator](#function-setplayeronelevator)
        - [Function: TrySetPlayerHomeSpaceShip](#function-trysetplayerhomespaceship)
        - [Function: GetPlayerHomeSpaceShip](#function-getplayerhomespaceship)
        - [Function: GetPlayerOwnedShips](#function-getplayerownedships)
        - [Function: SetPlayerRadioFrequency](#function-setplayerradiofrequency)
        - [Function: SetPlayerReportCrime](#function-setplayerreportcrime)
        - [Function: SetSittingRotation](#function-setsittingrotation)
        - [Function: ShakeCamera](#function-shakecamera)
        - [Function: ShakeController](#function-shakecontroller)
        - [Function: SetLocalTime](#function-setlocaltime)
        - [Function: GetLocalTime](#function-getlocaltime)
        - [Function: ShowContrabandScanWarning](#function-showcontrabandscanwarning)
        - [Function: ShowCustomWatchAlert](#function-showcustomwatchalert)
        - [Function: ShowFatigueWarningOnHUD](#function-showfatiguewarningonhud)
        - [Function: ShowMissionBoardMenu](#function-showmissionboardmenu)
        - [Function: ShowRaceMenu](#function-showracemenu)
        - [Function: ShowGalaxyStarMapMenu](#function-showgalaxystarmapmenu)
        - [Function: ShowTitleSequenceMenu](#function-showtitlesequencemenu)
        - [Function: HideTitleSequenceMenu](#function-hidetitlesequencemenu)
        - [Function: StartTitleSequence](#function-starttitlesequence)
        - [Function: TriggerScreenBlood](#function-triggerscreenblood)
        - [Function: PlayEventCamera](#function-playeventcamera)
        - [Function: StartDialogueCameraOrCenterOnTarget](#function-startdialoguecameraorcenterontarget)
        - [Function: StopDialogueCamera](#function-stopdialoguecamera)
        - [Function: TurnPlayerRadioOn](#function-turnplayerradioon)
        - [Function: UsingGamepad](#function-usinggamepad)
        - [Function: Warning](#function-warning)
    - [Script: Math](#script-math)
        - [Function: abs](#function-abs)
        - [Function: acos](#function-acos)
        - [Function: asin](#function-asin)
        - [Function: atan](#function-atan)
        - [Function: Ceiling](#function-ceiling)
        - [Function: cos](#function-cos)
        - [Function: DegreesToRadians](#function-degreestoradians)
        - [Function: Floor](#function-floor)
        - [Function: pow](#function-pow)
        - [Function: RadiansToDegrees](#function-radianstodegrees)
        - [Function: sin](#function-sin)
        - [Function: sqrt](#function-sqrt)
        - [Function: tan](#function-tan)
        - [Function: Max](#function-max)
        - [Function: Min](#function-min)
        - [Function: Clamp](#function-clamp)
        - [Function: Normalize](#function-normalize)
        - [Function: Round](#function-round)
        - [Function: ExtractDigit](#function-extractdigit)
        - [Function: HoursAsDays](#function-hoursasdays)
        - [Function: MinutesAsDays](#function-minutesasdays)
        - [Function: SecondsAsDays](#function-secondsasdays)
        - [Function: DaysAsHours](#function-daysashours)
        - [Function: DaysAsMinutes](#function-daysasminutes)
        - [Function: DaysAsSeconds](#function-daysasseconds)
    - [Script: ScriptObject](#script-scriptobject)
        - [Event: OnActorValueChanged](#event-onactorvaluechanged)
        - [Event: OnActorValueGreaterThan](#event-onactorvaluegreaterthan)
        - [Event: OnActorValueLessThan](#event-onactorvaluelessthan)
        - [Event: OnAffinityEventSent](#event-onaffinityeventsent)
        - [Event: OnAnimationEvent](#event-onanimationevent)
        - [Event: OnAnimationEventUnregistered](#event-onanimationeventunregistered)
        - [Event: OnBeginState](#event-onbeginstate)
        - [Event: OnChallengeCompleted](#event-onchallengecompleted)
        - [Event: OnDistanceLessThan](#event-ondistancelessthan)
        - [Event: OnDistanceGreaterThan](#event-ondistancegreaterthan)
        - [Event: OnEndState](#event-onendstate)
        - [Event: OnGainLOS](#event-ongainlos)
        - [Event: OnHit](#event-onhit)
        - [Event: OnInit](#event-oninit)
        - [Event: OnLostLOS](#event-onlostlos)
        - [Event: OnMagicEffectApply](#event-onmagiceffectapply)
        - [Event: OnMenuOpenCloseEvent](#event-onmenuopencloseevent)
        - [Event: OnPlayerFastTravel](#event-onplayerfasttravel)
        - [Event: OnPlayerSleepStart](#event-onplayersleepstart)
        - [Event: OnPlayerSleepStop](#event-onplayersleepstop)
        - [Event: OnPlayerTeleport](#event-onplayerteleport)
        - [Event: OnPlayerWaitStart](#event-onplayerwaitstart)
        - [Event: OnPlayerWaitStop](#event-onplayerwaitstop)
        - [Event: OnRadiationDamage](#event-onradiationdamage)
        - [Event: OnTimer](#event-ontimer)
        - [Event: OnTimerGameTime](#event-ontimergametime)
        - [Event: OnTrackedStatsEvent](#event-ontrackedstatsevent)
        - [Event: OnStarmapTargetSelectEvent](#event-onstarmaptargetselectevent)
        - [Event: OnPlanetSiteSelectEvent](#event-onplanetsiteselectevent)
        - [Event: OnTutorialEvent](#event-ontutorialevent)
        - [Event: OnGameplayOptionChanged](#event-ongameplayoptionchanged)
        - [Function: AddInventoryEventFilter](#function-addinventoryeventfilter)
        - [Function: CallFunction](#function-callfunction)
        - [Function: CallFunctionNoWait](#function-callfunctionnowait)
        - [Function: CancelTimer](#function-canceltimer)
        - [Function: CancelTimerGameTime](#function-canceltimergametime)
        - [Function: GetPropertyValue](#function-getpropertyvalue)
        - [Function: GetState](#function-getstate)
        - [Function: GotoState](#function-gotostate)
        - [Function: CastAs](#function-castas)
        - [Function: PauseTimer](#function-pausetimer)
        - [Function: PauseTimerGameTime](#function-pausetimergametime)
        - [Function: IsBoundGameObjectAvailable](#function-isboundgameobjectavailable)
        - [Function: RegisterForActorValueChangedEvent](#function-registerforactorvaluechangedevent)
        - [Function: RegisterForActorValueGreaterThanEvent](#function-registerforactorvaluegreaterthanevent)
        - [Function: RegisterForActorValueLessThanEvent](#function-registerforactorvaluelessthanevent)
        - [Function: RegisterForAffinityEvent](#function-registerforaffinityevent)
        - [Function: RegisterForAnimationEvent](#function-registerforanimationevent)
        - [Function: RegisterForChallengeEvents](#function-registerforchallengeevents)
        - [Function: RegisterForCustomEvent](#function-registerforcustomevent)
        - [Function: RegisterForDetectionLOSGain](#function-registerfordetectionlosgain)
        - [Function: RegisterForDetectionLOSLost](#function-registerfordetectionloslost)
        - [Function: RegisterForDirectLOSGain](#function-registerfordirectlosgain)
        - [Function: RegisterForDirectLOSLost](#function-registerfordirectloslost)
        - [Function: RegisterForDistanceLessThanEvent](#function-registerfordistancelessthanevent)
        - [Function: RegisterForDistanceGreaterThanEvent](#function-registerfordistancegreaterthanevent)
        - [Function: RegisterForHitEvent](#function-registerforhitevent)
        - [Function: RegisterForHitEventAggressorRefArray](#function-registerforhiteventaggressorrefarray)
        - [Function: RegisterForHitEventAggressorFactionArray](#function-registerforhiteventaggressorfactionarray)
        - [Function: RegisterForMagicEffectApplyEvent](#function-registerformagiceffectapplyevent)
        - [Function: RegisterForMenuOpenCloseEvent](#function-registerformenuopencloseevent)
        - [Function: RegisterForPlayerSleep](#function-registerforplayersleep)
        - [Function: RegisterForPlayerTeleport](#function-registerforplayerteleport)
        - [Function: RegisterForPlayerWait](#function-registerforplayerwait)
        - [Function: RegisterForRadiationDamageEvent](#function-registerforradiationdamageevent)
        - [Function: RegisterForRemoteEvent](#function-registerforremoteevent)
        - [Function: RegisterForTrackedStatsEvent](#function-registerfortrackedstatsevent)
        - [Function: RegisterForStarmapTargetSelectEvent](#function-registerforstarmaptargetselectevent)
        - [Function: RegisterForPlanetSiteSelectEvent](#function-registerforplanetsiteselectevent)
        - [Function: RegisterForTutorialEvent](#function-registerfortutorialevent)
        - [Function: RegisterForGameplayOptionChangedEvent](#function-registerforgameplayoptionchangedevent)
        - [Function: RemoveAllInventoryEventFilters](#function-removeallinventoryeventfilters)
        - [Function: RemoveInventoryEventFilter](#function-removeinventoryeventfilter)
        - [Function: SendCustomEvent](#function-sendcustomevent)
        - [Function: SetPropertyValue](#function-setpropertyvalue)
        - [Function: SetPropertyValueNoWait](#function-setpropertyvaluenowait)
        - [Function: StartTimer](#function-starttimer)
        - [Function: StartTimerGameTime](#function-starttimergametime)
        - [Function: UnregisterForActorValueChangedEvent](#function-unregisterforactorvaluechangedevent)
        - [Function: UnregisterForActorValueGreaterThanEvent](#function-unregisterforactorvaluegreaterthanevent)
        - [Function: UnregisterForActorValueLessThanEvent](#function-unregisterforactorvaluelessthanevent)
        - [Function: UnregisterForAffinityEvent](#function-unregisterforaffinityevent)
        - [Function: UnregisterForAllActorValueEvents](#function-unregisterforallactorvalueevents)
        - [Function: UnregisterForAllAffinityEvents](#function-unregisterforallaffinityevents)
        - [Function: UnregisterForAllEvents](#function-unregisterforallevents)
        - [Function: UnregisterForAllCustomEvents](#function-unregisterforallcustomevents)
        - [Function: UnregisterForAllHitEvents](#function-unregisterforallhitevents)
        - [Function: UnregisterForAllMagicEffectApplyEvents](#function-unregisterforallmagiceffectapplyevents)
        - [Function: UnregisterForAllMenuOpenCloseEvents](#function-unregisterforallmenuopencloseevents)
        - [Function: UnregisterForAllRadiationDamageEvents](#function-unregisterforallradiationdamageevents)
        - [Function: UnregisterForAllRemoteEvents](#function-unregisterforallremoteevents)
        - [Function: UnregisterForAllTrackedStatsEvents](#function-unregisterforalltrackedstatsevents)
        - [Function: UnregisterForAnimationEvent](#function-unregisterforanimationevent)
        - [Function: UnregisterForChallengeEvents](#function-unregisterforchallengeevents)
        - [Function: UnregisterForCustomEvent](#function-unregisterforcustomevent)
        - [Function: UnregisterForDistanceEvents](#function-unregisterfordistanceevents)
        - [Function: UnregisterForHitEvent](#function-unregisterforhitevent)
        - [Function: UnregisterForLOS](#function-unregisterforlos)
        - [Function: UnregisterForMagicEffectApplyEvent](#function-unregisterformagiceffectapplyevent)
        - [Function: UnregisterForMenuOpenCloseEvent](#function-unregisterformenuopencloseevent)
        - [Function: UnregisterForPlayerSleep](#function-unregisterforplayersleep)
        - [Function: UnregisterForPlayerTeleport](#function-unregisterforplayerteleport)
        - [Function: UnregisterForPlayerWait](#function-unregisterforplayerwait)
        - [Function: UnregisterForRadiationDamageEvent](#function-unregisterforradiationdamageevent)
        - [Function: UnregisterForRemoteEvent](#function-unregisterforremoteevent)
        - [Function: UnregisterForTrackedStatsEvent](#function-unregisterfortrackedstatsevent)
        - [Function: UnregisterForTrackedStatsEventThreshold](#function-unregisterfortrackedstatseventthreshold)
        - [Function: UnregisterForStarmapTargetSelectEvent](#function-unregisterforstarmaptargetselectevent)
        - [Function: UnregisterForPlanetSiteSelectEvent](#function-unregisterforplanetsiteselectevent)
        - [Function: UnregisterForTutorialEvent](#function-unregisterfortutorialevent)
        - [Function: UnregisterForGameplayOptionChangedEvent](#function-unregisterforgameplayoptionchangedevent)
        - [Script: ActiveMagicEffect](#script-activemagiceffect)
            - [Event: OnEffectStart](#event-oneffectstart)
            - [Event: OnEffectFinish](#event-oneffectfinish)
            - [Event: OnActivate](#event-onactivate)
            - [Event: OnBuilderMenuSelect](#event-onbuildermenuselect)
            - [Event: OnCellAttach](#event-oncellattach)
            - [Event: OnCellDetach](#event-oncelldetach)
            - [Event: OnCellLoad](#event-oncellload)
            - [Event: OnClose](#event-onclose)
            - [Event: OnContainerChanged](#event-oncontainerchanged)
            - [Event: OnCrewAssigned](#event-oncrewassigned)
            - [Event: OnCrewDismissed](#event-oncrewdismissed)
            - [Event: OnDestroyed](#event-ondestroyed)
            - [Event: OnDestructionStageChanged](#event-ondestructionstagechanged)
            - [Event: OnEnterFurniture](#event-onenterfurniture)
            - [Event: OnEquipped](#event-onequipped)
            - [Event: OnExitFurniture](#event-onexitfurniture)
            - [Event: OnGrab](#event-ongrab)
            - [Event: OnItemAdded](#event-onitemadded)
            - [Event: OnItemRemoved](#event-onitemremoved)
            - [Event: OnLoad](#event-onload)
            - [Event: OnLockStateChanged](#event-onlockstatechanged)
            - [Event: OnMapMarkerDiscovered](#event-onmapmarkerdiscovered)
            - [Event: OnObjectRepaired](#event-onobjectrepaired)
            - [Event: OnObjectDestroyed](#event-onobjectdestroyed)
            - [Event: OnOpen](#event-onopen)
            - [Event: OnOutpostItemPowerOff](#event-onoutpostitempoweroff)
            - [Event: OnOutpostItemPowerOn](#event-onoutpostitempoweron)
            - [Event: OnPipboyRadioDetection](#event-onpipboyradiodetection)
            - [Event: OnPlayerDialogueTarget](#event-onplayerdialoguetarget)
            - [Event: OnPowerOn](#event-onpoweron)
            - [Event: OnPowerOff](#event-onpoweroff)
            - [Event: OnQuickContainerOpened](#event-onquickcontaineropened)
            - [Event: OnRead](#event-onread)
            - [Event: OnRelease](#event-onrelease)
            - [Event: OnReset](#event-onreset)
            - [Event: OnScanned](#event-onscanned)
            - [Event: OnSell](#event-onsell)
            - [Event: OnTerminalMenuItemRun](#event-onterminalmenuitemrun)
            - [Event: OnWorkshopCargoLinkChanged](#event-onworkshopcargolinkchanged)
            - [Event: OnSpellCast](#event-onspellcast)
            - [Event: OnTranslationAlmostComplete](#event-ontranslationalmostcomplete)
            - [Event: OnTranslationComplete](#event-ontranslationcomplete)
            - [Event: OnTranslationFailed](#event-ontranslationfailed)
            - [Event: OnTrapHitStart](#event-ontraphitstart)
            - [Event: OnTrapHitStop](#event-ontraphitstop)
            - [Event: OnTriggerEnter](#event-ontriggerenter)
            - [Event: OnTriggerLeave](#event-ontriggerleave)
            - [Event: OnUnequipped](#event-onunequipped)
            - [Event: OnUnload](#event-onunload)
            - [Event: OnWorkshopFlyCam](#event-onworkshopflycam)
            - [Event: OnWorkshopMode](#event-onworkshopmode)
            - [Event: OnWorkshopObjectGrabbed](#event-onworkshopobjectgrabbed)
            - [Event: OnWorkshopObjectMoved](#event-onworkshopobjectmoved)
            - [Event: OnWorkshopObjectPlaced](#event-onworkshopobjectplaced)
            - [Event: OnWorkshopObjectRemoved](#event-onworkshopobjectremoved)
            - [Event: OnWorkshopOutputLink](#event-onworkshopoutputlink)
            - [Event: OnWorkshopNPCTransfer](#event-onworkshopnpctransfer)
            - [Event: OnActorActivatedRef](#event-onactoractivatedref)
            - [Event: OnAffinityEvent](#event-onaffinityevent)
            - [Event: OnCombatListAdded](#event-oncombatlistadded)
            - [Event: OnCombatListRemoved](#event-oncombatlistremoved)
            - [Event: OnCombatStateChanged](#event-oncombatstatechanged)
            - [Event: OnCommandModeCompleteCommand](#event-oncommandmodecompletecommand)
            - [Event: OnCommandModeEnter](#event-oncommandmodeenter)
            - [Event: OnCommandModeExit](#event-oncommandmodeexit)
            - [Event: OnCommandModeGiveCommand](#event-oncommandmodegivecommand)
            - [Event: OnCompanionDismiss](#event-oncompaniondismiss)
            - [Event: OnConsciousnessStateChanged](#event-onconsciousnessstatechanged)
            - [Event: OnCripple](#event-oncripple)
            - [Event: OnDeferredKill](#event-ondeferredkill)
            - [Event: OnDeath](#event-ondeath)
            - [Event: OnDifficultyChanged](#event-ondifficultychanged)
            - [Event: OnDying](#event-ondying)
            - [Event: OnEnterBleedout](#event-onenterbleedout)
            - [Event: OnEnterOutpostBeaconMode](#event-onenteroutpostbeaconmode)
            - [Event: OnEnterShipInterior](#event-onentershipinterior)
            - [Event: OnEnterSneaking](#event-onentersneaking)
            - [Event: OnEscortWaitStart](#event-onescortwaitstart)
            - [Event: OnEscortWaitStop](#event-onescortwaitstop)
            - [Event: OnExitShipInterior](#event-onexitshipinterior)
            - [Event: OnPlayerFollowerWarp](#event-onplayerfollowerwarp)
            - [Event: OnGetUp](#event-ongetup)
            - [Event: OnHomeShipSet](#event-onhomeshipset)
            - [Event: OnPlayerFailedPlotRoute](#event-onplayerfailedplotroute)
            - [Event: OnPlayerModifiedShip](#event-onplayermodifiedship)
            - [Event: OnItemEquipped](#event-onitemequipped)
            - [Event: OnItemUnequipped](#event-onitemunequipped)
            - [Event: OnKill](#event-onkill)
            - [Event: OnLocationChange](#event-onlocationchange)
            - [Event: OnPackageChange](#event-onpackagechange)
            - [Event: OnPackageEnd](#event-onpackageend)
            - [Event: OnPackageStart](#event-onpackagestart)
            - [Event: OnPartialCripple](#event-onpartialcripple)
            - [Event: OnPickLock](#event-onpicklock)
            - [Event: OnPickpocketFailed](#event-onpickpocketfailed)
            - [Event: OnPlayerCompleteResearch](#event-onplayercompleteresearch)
            - [Event: OnPlayerCraftItem](#event-onplayercraftitem)
            - [Event: OnPlayerCreateRobot](#event-onplayercreaterobot)
            - [Event: OnPlayerEnterVertibird](#event-onplayerentervertibird)
            - [Event: OnPlayerFallLongDistance](#event-onplayerfalllongdistance)
            - [Event: OnPlayerFireWeapon](#event-onplayerfireweapon)
            - [Event: OnPlayerHealTeammate](#event-onplayerhealteammate)
            - [Event: OnPlayerItemAdded](#event-onplayeritemadded)
            - [Event: OnPlayerLoadGame](#event-onplayerloadgame)
            - [Event: OnPlayerLoiteringBegin](#event-onplayerloiteringbegin)
            - [Event: OnPlayerLoiteringEnd](#event-onplayerloiteringend)
            - [Event: OnPlayerModArmorWeapon](#event-onplayermodarmorweapon)
            - [Event: OnPlayerModRobot](#event-onplayermodrobot)
            - [Event: OnPlayerSwimming](#event-onplayerswimming)
            - [Event: OnPlayerUseWorkBench](#event-onplayeruseworkbench)
            - [Event: OnRaceSwitchComplete](#event-onraceswitchcomplete)
            - [Event: OnRecoverFromBleedout](#event-onrecoverfrombleedout)
            - [Event: OnSit](#event-onsit)
            - [Event: OnSpeechChallengeAvailable](#event-onspeechchallengeavailable)
            - [Event: OnPlayerPlanetSurveyComplete](#event-onplayerplanetsurveycomplete)
            - [Event: OnPlayerScannedObject](#event-onplayerscannedobject)
            - [Event: OnOutpostPlaced](#event-onoutpostplaced)
            - [Event: OnPlayerArrested](#event-onplayerarrested)
            - [Event: OnPlayerAssaultActor](#event-onplayerassaultactor)
            - [Event: OnPlayerCrimeGold](#event-onplayercrimegold)
            - [Event: OnPlayerJail](#event-onplayerjail)
            - [Event: OnPlayerPayFine](#event-onplayerpayfine)
            - [Event: OnPlayerMurderActor](#event-onplayermurderactor)
            - [Event: OnPlayerTrespass](#event-onplayertrespass)
            - [Event: OnPlayerBuyShip](#event-onplayerbuyship)
            - [Event: OnPlayerSellShip](#event-onplayersellship)
            - [Event: OnShipBought](#event-onshipbought)
            - [Event: OnShipDock](#event-onshipdock)
            - [Event: OnShipFarTravel](#event-onshipfartravel)
            - [Event: OnShipGravJump](#event-onshipgravjump)
            - [Event: OnShipLanding](#event-onshiplanding)
            - [Event: OnShipRampDown](#event-onshiprampdown)
            - [Event: OnShipRefueled](#event-onshiprefueled)
            - [Event: OnShipScan](#event-onshipscan)
            - [Event: OnShipSold](#event-onshipsold)
            - [Event: OnShipSystemDamaged](#event-onshipsystemdamaged)
            - [Event: OnShipSystemPowerChange](#event-onshipsystempowerchange)
            - [Event: OnShipSystemRepaired](#event-onshipsystemrepaired)
            - [Event: OnShipTakeOff](#event-onshiptakeoff)
            - [Event: OnShipUndock](#event-onshipundock)
            - [Function: Dispel](#function-dispel)
            - [Function: GetBaseObject](#function-getbaseobject)
            - [Function: GetCasterActor](#function-getcasteractor)
            - [Function: GetDuration](#function-getduration)
            - [Function: GetElapsedTime](#function-getelapsedtime)
            - [Function: GetMagicItem](#function-getmagicitem)
            - [Function: GetMagnitude](#function-getmagnitude)
            - [Function: GetResistanceValue](#function-getresistancevalue)
            - [Function: GetTargetActor](#function-gettargetactor)
            - [Function: StartObjectProfiling](#function-startobjectprofiling)
            - [Function: StopObjectProfiling](#function-stopobjectprofiling)
        - [Script: Alias](#script-alias)
            - [Event: OnAliasInit](#event-onaliasinit)
            - [Event: OnAliasReset](#event-onaliasreset)
            - [Event: OnAliasShutdown](#event-onaliasshutdown)
            - [Event: OnAliasStarted](#event-onaliasstarted)
            - [Function: GetOwningQuest](#function-getowningquest)
            - [Function: RefillAlias](#function-refillalias)
            - [Function: RefillDependentAliases](#function-refilldependentaliases)
            - [Function: StartObjectProfiling](#function-startobjectprofiling-1)
            - [Function: StopObjectProfiling](#function-stopobjectprofiling-1)
            - [Function: IsFilled](#function-isfilled)
            - [Function: IsSameType](#function-issametype)
            - [Function: CopyIntoAlias](#function-copyintoalias)
            - [Script: LocationAlias](#script-locationalias)
                - [Function: Clear](#function-clear)
                - [Function: GetLocation](#function-getlocation)
                - [Function: ForceLocationTo](#function-forcelocationto)
                - [Function: ClearAndRefillAlias](#function-clearandrefillalias)
            - [Script: RefCollectionAlias](#script-refcollectionalias)
                - [Event: OnAliasChanged](#event-onaliaschanged)
                - [Event: OnActivate](#event-onactivate-1)
                - [Event: OnBuilderMenuSelect](#event-onbuildermenuselect-1)
                - [Event: OnCellAttach](#event-oncellattach-1)
                - [Event: OnCellDetach](#event-oncelldetach-1)
                - [Event: OnCellLoad](#event-oncellload-1)
                - [Event: OnClose](#event-onclose-1)
                - [Event: OnContainerChanged](#event-oncontainerchanged-1)
                - [Event: OnCrewAssigned](#event-oncrewassigned-1)
                - [Event: OnCrewDismissed](#event-oncrewdismissed-1)
                - [Event: OnDestroyed](#event-ondestroyed-1)
                - [Event: OnDestructionStageChanged](#event-ondestructionstagechanged-1)
                - [Event: OnEnterFurniture](#event-onenterfurniture-1)
                - [Event: OnEquipped](#event-onequipped-1)
                - [Event: OnExitFurniture](#event-onexitfurniture-1)
                - [Event: OnGrab](#event-ongrab-1)
                - [Event: OnItemAdded](#event-onitemadded-1)
                - [Event: OnItemRemoved](#event-onitemremoved-1)
                - [Event: OnLoad](#event-onload-1)
                - [Event: OnLockStateChanged](#event-onlockstatechanged-1)
                - [Event: OnMapMarkerDiscovered](#event-onmapmarkerdiscovered-1)
                - [Event: OnObjectRepaired](#event-onobjectrepaired-1)
                - [Event: OnObjectDestroyed](#event-onobjectdestroyed-1)
                - [Event: OnOpen](#event-onopen-1)
                - [Event: OnOutpostItemPowerOff](#event-onoutpostitempoweroff-1)
                - [Event: OnOutpostItemPowerOn](#event-onoutpostitempoweron-1)
                - [Event: OnPipboyRadioDetection](#event-onpipboyradiodetection-1)
                - [Event: OnPowerOn](#event-onpoweron-1)
                - [Event: OnPowerOff](#event-onpoweroff-1)
                - [Event: OnQuickContainerOpened](#event-onquickcontaineropened-1)
                - [Event: OnRead](#event-onread-1)
                - [Event: OnRelease](#event-onrelease-1)
                - [Event: OnReset](#event-onreset-1)
                - [Event: OnScanned](#event-onscanned-1)
                - [Event: OnSell](#event-onsell-1)
                - [Event: OnShipDock](#event-onshipdock-1)
                - [Event: OnShipFarTravel](#event-onshipfartravel-1)
                - [Event: OnShipGravJump](#event-onshipgravjump-1)
                - [Event: OnShipLanding](#event-onshiplanding-1)
                - [Event: OnShipSystemPowerChange](#event-onshipsystempowerchange-1)
                - [Event: OnShipTakeOff](#event-onshiptakeoff-1)
                - [Event: OnShipUndock](#event-onshipundock-1)
                - [Event: OnSpellCast](#event-onspellcast-1)
                - [Event: OnTerminalMenuItemRun](#event-onterminalmenuitemrun-1)
                - [Event: OnTranslationAlmostComplete](#event-ontranslationalmostcomplete-1)
                - [Event: OnTranslationComplete](#event-ontranslationcomplete-1)
                - [Event: OnTranslationFailed](#event-ontranslationfailed-1)
                - [Event: OnTrapHitStart](#event-ontraphitstart-1)
                - [Event: OnTrapHitStop](#event-ontraphitstop-1)
                - [Event: OnTriggerEnter](#event-ontriggerenter-1)
                - [Event: OnTriggerLeave](#event-ontriggerleave-1)
                - [Event: OnUnequipped](#event-onunequipped-1)
                - [Event: OnUnload](#event-onunload-1)
                - [Event: OnWorkshopCargoLinkChanged](#event-onworkshopcargolinkchanged-1)
                - [Event: OnWorkshopFlyCam](#event-onworkshopflycam-1)
                - [Event: OnWorkshopMode](#event-onworkshopmode-1)
                - [Event: OnWorkshopObjectGrabbed](#event-onworkshopobjectgrabbed-1)
                - [Event: OnWorkshopObjectMoved](#event-onworkshopobjectmoved-1)
                - [Event: OnWorkshopObjectPlaced](#event-onworkshopobjectplaced-1)
                - [Event: OnWorkshopObjectRemoved](#event-onworkshopobjectremoved-1)
                - [Event: OnWorkshopOutputLink](#event-onworkshopoutputlink-1)
                - [Event: OnWorkshopNPCTransfer](#event-onworkshopnpctransfer-1)
                - [Event: OnActorActivatedRef](#event-onactoractivatedref-1)
                - [Event: OnAffinityEvent](#event-onaffinityevent-1)
                - [Event: OnCombatListAdded](#event-oncombatlistadded-1)
                - [Event: OnCombatListRemoved](#event-oncombatlistremoved-1)
                - [Event: OnCombatStateChanged](#event-oncombatstatechanged-1)
                - [Event: OnCommandModeCompleteCommand](#event-oncommandmodecompletecommand-1)
                - [Event: OnCommandModeEnter](#event-oncommandmodeenter-1)
                - [Event: OnCommandModeExit](#event-oncommandmodeexit-1)
                - [Event: OnCommandModeGiveCommand](#event-oncommandmodegivecommand-1)
                - [Event: OnCompanionDismiss](#event-oncompaniondismiss-1)
                - [Event: OnConsciousnessStateChanged](#event-onconsciousnessstatechanged-1)
                - [Event: OnCripple](#event-oncripple-1)
                - [Event: OnDeferredKill](#event-ondeferredkill-1)
                - [Event: OnDeath](#event-ondeath-1)
                - [Event: OnDifficultyChanged](#event-ondifficultychanged-1)
                - [Event: OnDying](#event-ondying-1)
                - [Event: OnEnterBleedout](#event-onenterbleedout-1)
                - [Event: OnEnterOutpostBeaconMode](#event-onenteroutpostbeaconmode-1)
                - [Event: OnEnterShipInterior](#event-onentershipinterior-1)
                - [Event: OnEnterSneaking](#event-onentersneaking-1)
                - [Event: OnEscortWaitStart](#event-onescortwaitstart-1)
                - [Event: OnEscortWaitStop](#event-onescortwaitstop-1)
                - [Event: OnExitShipInterior](#event-onexitshipinterior-1)
                - [Event: OnPlayerFollowerWarp](#event-onplayerfollowerwarp-1)
                - [Event: OnGetUp](#event-ongetup-1)
                - [Event: OnHomeShipSet](#event-onhomeshipset-1)
                - [Event: OnOutpostPlaced](#event-onoutpostplaced-1)
                - [Event: OnPlayerFailedPlotRoute](#event-onplayerfailedplotroute-1)
                - [Event: OnPlayerModifiedShip](#event-onplayermodifiedship-1)
                - [Event: OnItemEquipped](#event-onitemequipped-1)
                - [Event: OnItemUnequipped](#event-onitemunequipped-1)
                - [Event: OnKill](#event-onkill-1)
                - [Event: OnLocationChange](#event-onlocationchange-1)
                - [Event: OnPackageChange](#event-onpackagechange-1)
                - [Event: OnPackageEnd](#event-onpackageend-1)
                - [Event: OnPackageStart](#event-onpackagestart-1)
                - [Event: OnPartialCripple](#event-onpartialcripple-1)
                - [Event: OnPickLock](#event-onpicklock-1)
                - [Event: OnPickpocketFailed](#event-onpickpocketfailed-1)
                - [Event: OnPlayerCompleteResearch](#event-onplayercompleteresearch-1)
                - [Event: OnPlayerCraftItem](#event-onplayercraftitem-1)
                - [Event: OnPlayerCreateRobot](#event-onplayercreaterobot-1)
                - [Event: OnPlayerDialogueTarget](#event-onplayerdialoguetarget-1)
                - [Event: OnPlayerEnterVertibird](#event-onplayerentervertibird-1)
                - [Event: OnPlayerFallLongDistance](#event-onplayerfalllongdistance-1)
                - [Event: OnPlayerFireWeapon](#event-onplayerfireweapon-1)
                - [Event: OnPlayerHealTeammate](#event-onplayerhealteammate-1)
                - [Event: OnPlayerItemAdded](#event-onplayeritemadded-1)
                - [Event: OnPlayerLoadGame](#event-onplayerloadgame-1)
                - [Event: OnPlayerLoiteringBegin](#event-onplayerloiteringbegin-1)
                - [Event: OnPlayerLoiteringEnd](#event-onplayerloiteringend-1)
                - [Event: OnPlayerModArmorWeapon](#event-onplayermodarmorweapon-1)
                - [Event: OnPlayerModRobot](#event-onplayermodrobot-1)
                - [Event: OnPlayerSwimming](#event-onplayerswimming-1)
                - [Event: OnPlayerUseWorkBench](#event-onplayeruseworkbench-1)
                - [Event: OnRaceSwitchComplete](#event-onraceswitchcomplete-1)
                - [Event: OnRecoverFromBleedout](#event-onrecoverfrombleedout-1)
                - [Event: OnSit](#event-onsit-1)
                - [Event: OnSpeechChallengeAvailable](#event-onspeechchallengeavailable-1)
                - [Event: OnPlayerPlanetSurveyComplete](#event-onplayerplanetsurveycomplete-1)
                - [Event: OnPlayerScannedObject](#event-onplayerscannedobject-1)
                - [Event: OnPlayerArrested](#event-onplayerarrested-1)
                - [Event: OnPlayerAssaultActor](#event-onplayerassaultactor-1)
                - [Event: OnPlayerCrimeGold](#event-onplayercrimegold-1)
                - [Event: OnPlayerJail](#event-onplayerjail-1)
                - [Event: OnPlayerPayFine](#event-onplayerpayfine-1)
                - [Event: OnPlayerMurderActor](#event-onplayermurderactor-1)
                - [Event: OnPlayerTrespass](#event-onplayertrespass-1)
                - [Event: OnPlayerBuyShip](#event-onplayerbuyship-1)
                - [Event: OnPlayerSellShip](#event-onplayersellship-1)
                - [Event: OnShipBought](#event-onshipbought-1)
                - [Event: OnShipSold](#event-onshipsold-1)
                - [Event: OnShipSystemDamaged](#event-onshipsystemdamaged-1)
                - [Event: OnShipSystemRepaired](#event-onshipsystemrepaired-1)
                - [Event: OnShipRampDown](#event-onshiprampdown-1)
                - [Event: OnShipRefueled](#event-onshiprefueled-1)
                - [Event: OnShipScan](#event-onshipscan-1)
                - [Function: AddToFaction](#function-addtofaction)
                - [Function: BlockActivation](#function-blockactivation)
                - [Function: GetActorAt](#function-getactorat)
                - [Function: GetShipAt](#function-getshipat)
                - [Function: GetRandom](#function-getrandom)
                - [Function: GetRandomObjects](#function-getrandomobjects)
                - [Function: GetFirstOwnedObject](#function-getfirstownedobject)
                - [Function: EnableAll](#function-enableall)
                - [Function: DisableAll](#function-disableall)
                - [Function: EvaluateAll](#function-evaluateall)
                - [Function: MoveAllTo](#function-moveallto)
                - [Function: MoveAllToPackageLocation](#function-movealltopackagelocation)
                - [Function: IsOwnedObjectInList](#function-isownedobjectinlist)
                - [Function: IsDetectedBy](#function-isdetectedby)
                - [Function: HasDetectionLOS](#function-hasdetectionlos)
                - [Function: SetOpen](#function-setopen)
                - [Function: Lock](#function-lock)
                - [Function: KillAll](#function-killall)
                - [Function: StartCombatAll](#function-startcombatall)
                - [Function: RemoveFromFaction](#function-removefromfaction)
                - [Function: RemoveFromAllFactions](#function-removefromallfactions)
                - [Function: ResetAll](#function-resetall)
                - [Function: SetGhost](#function-setghost)
                - [Function: SetProtected](#function-setprotected)
                - [Function: SetEssential](#function-setessential)
                - [Function: StopCombat](#function-stopcombat)
                - [Function: StopCombatAlarm](#function-stopcombatalarm)
                - [Function: AddRefCollection](#function-addrefcollection)
                - [Function: RemoveRefCollection](#function-removerefcollection)
                - [Function: AddArray](#function-addarray)
                - [Function: GetCountDead](#function-getcountdead)
                - [Function: GetCountDeadOr3DUnloaded](#function-getcountdeador3dunloaded)
                - [Function: GetCountAliveAnd3DLoaded](#function-getcountaliveand3dloaded)
                - [Function: GetCountDisabled](#function-getcountdisabled)
                - [Function: RemoveDisabled](#function-removedisabled)
                - [Function: SetValue](#function-setvalue)
                - [Function: LinkCollectionTo](#function-linkcollectionto)
                - [Function: SetUnconscious](#function-setunconscious)
                - [Function: AddRef](#function-addref)
                - [Function: Find](#function-find)
                - [Function: GetArray](#function-getarray)
                - [Function: GetActorArray](#function-getactorarray)
                - [Function: GetAt](#function-getat)
                - [Function: GetCount](#function-getcount)
                - [Function: RemoveAll](#function-removeall)
                - [Function: RemoveRef](#function-removeref)
            - [Script: ReferenceAlias](#script-referencealias)
        - [Script: Form](#script-form)
            - [Script: Action](#script-action)
            - [Script: Activator](#script-activator)
                - [Function: IsRadio](#function-isradio)
                - [Script: Flora](#script-flora)
                - [Script: Furniture](#script-furniture)
                    - [Function: GetAssociatedForm](#function-getassociatedform)
                - [Script: TalkingActivator](#script-talkingactivator)
            - [Script: ActorBase](#script-actorbase)
            - [Script: ActorValue](#script-actorvalue)
            - [Script: AffinityEvent](#script-affinityevent)
            - [Script: Ammo](#script-ammo)
            - [Script: Armor](#script-armor)
            - [Script: AssociationType](#script-associationtype)
            - [Script: Book](#script-book)
            - [Script: CameraShot](#script-camerashot)
            - [Script: Cell](#script-cell)
            - [Script: Challenge](#script-challenge)
            - [Script: Class](#script-class)
            - [Script: CombatStyle](#script-combatstyle)
            - [Script: ConditionForm](#script-conditionform)
            - [Script: Container](#script-container)
            - [Script: Curve](#script-curve)
            - [Script: Door](#script-door)
            - [Script: EffectShader](#script-effectshader)
            - [Script: Enchantment](#script-enchantment)
            - [Script: Explosion](#script-explosion)
            - [Script: Faction](#script-faction)
            - [Script: FormList](#script-formlist)
            - [Script: GameplayOption](#script-gameplayoption)
            - [Script: GlobalVariable](#script-globalvariable)
            - [Script: Hazard](#script-hazard)
            - [Script: HeadPart](#script-headpart)
            - [Script: Idle](#script-idle)
            - [Script: IdleMarker](#script-idlemarker)
            - [Script: ImageSpaceModifier](#script-imagespacemodifier)
            - [Script: ImpactDataSet](#script-impactdataset)
            - [Script: Ingredient](#script-ingredient)
            - [Script: InstanceNamingRules](#script-instancenamingrules)
            - [Script: Keyword](#script-keyword)
                - [Script: LocationRefType](#script-locationreftype)
            - [Script: LegendaryItem](#script-legendaryitem)
            - [Script: LeveledActor](#script-leveledactor)
            - [Script: LeveledItem](#script-leveleditem)
            - [Script: LeveledSpaceshipBase](#script-leveledspaceshipbase)
            - [Script: LeveledSpell](#script-leveledspell)
            - [Script: Light](#script-light)
            - [Script: Location](#script-location)
            - [Script: MagicEffect](#script-magiceffect)
            - [Script: Message](#script-message)
            - [Script: MiscObject](#script-miscobject)
                - [Script: ConstructibleObject](#script-constructibleobject)
                - [Script: Key](#script-key)
                - [Script: SoulGem](#script-soulgem)
            - [Script: MusicType](#script-musictype)
            - [Script: Note](#script-note)
            - [Script: ObjectMod](#script-objectmod)
            - [Script: ObjectReference](#script-objectreference)
                - [Script: Actor](#script-actor)
                - [Script: SpaceshipReference](#script-spaceshipreference)
            - [Script: Outfit](#script-outfit)
            - [Script: Package](#script-package)
            - [Script: PackIn](#script-packin)
            - [Script: Perk](#script-perk)
            - [Script: Planet](#script-planet)
            - [Script: Potion](#script-potion)
            - [Script: Projectile](#script-projectile)
            - [Script: Quest](#script-quest)
            - [Script: Race](#script-race)
            - [Script: ResearchProject](#script-researchproject)
            - [Script: Resource](#script-resource)
            - [Script: Scene](#script-scene)
            - [Script: Scroll](#script-scroll)
            - [Script: ShaderParticleGeometry](#script-shaderparticlegeometry)
            - [Script: Shout](#script-shout)
            - [Script: SpaceshipBase](#script-spaceshipbase)
            - [Script: SpeechChallengeObject](#script-speechchallengeobject)
            - [Script: Spell](#script-spell)
            - [Script: Static](#script-static)
                - [Script: MovableStatic](#script-movablestatic)
            - [Script: Terminal](#script-terminal)
            - [Script: TerminalMenu](#script-terminalmenu)
            - [Script: TextureSet](#script-textureset)
            - [Script: Topic](#script-topic)
            - [Script: TopicInfo](#script-topicinfo)
            - [Script: VisualEffect](#script-visualeffect)
            - [Script: VoiceType](#script-voicetype)
            - [Script: Weapon](#script-weapon)
            - [Script: Weather](#script-weather)
            - [Script: WordOfPower](#script-wordofpower)
            - [Script: WorldSpace](#script-worldspace)
            - [Script: WwiseEvent](#script-wwiseevent)
        - [Script: InputEnableLayer](#script-inputenablelayer)
            - [Function: Create](#function-create)
            - [Function: Delete](#function-delete)
            - [Function: DisablePlayerControls](#function-disableplayercontrols)
            - [Function: EnableActivate](#function-enableactivate)
            - [Function: EnableVATS](#function-enablevats)
            - [Function: EnableCamSwitch](#function-enablecamswitch)
            - [Function: EnableFarTravel](#function-enablefartravel)
            - [Function: EnableFastTravel](#function-enablefasttravel)
            - [Function: EnableFavorites](#function-enablefavorites)
            - [Function: EnableGravJump](#function-enablegravjump)
            - [Function: EnableTakeoff](#function-enabletakeoff)
            - [Function: EnableFighting](#function-enablefighting)
            - [Function: EnableJournal](#function-enablejournal)
            - [Function: EnableJumping](#function-enablejumping)
            - [Function: EnableLocationDiscovery](#function-enablelocationdiscovery)
            - [Function: EnableLooking](#function-enablelooking)
            - [Function: EnableMenu](#function-enablemenu)
            - [Function: EnableMovement](#function-enablemovement)
            - [Function: EnableRunning](#function-enablerunning)
            - [Function: EnableSprinting](#function-enablesprinting)
            - [Function: EnableZKey](#function-enablezkey)
            - [Function: EnableHandscanner](#function-enablehandscanner)
            - [Function: EnablePlayerControls](#function-enableplayercontrols)
            - [Function: EnableInventoryMenuAccess](#function-enableinventorymenuaccess)
            - [Function: EnableSneaking](#function-enablesneaking)
            - [Function: IsActivateEnabled](#function-isactivateenabled)
            - [Function: IsVATSEnabled](#function-isvatsenabled)
            - [Function: IsCamSwitchEnabled](#function-iscamswitchenabled)
            - [Function: IsFarTravelEnabled](#function-isfartravelenabled)
            - [Function: IsFastTravelEnabled](#function-isfasttravelenabled-1)
            - [Function: IsFavoritesEnabled](#function-isfavoritesenabled)
            - [Function: IsGravJumpEnabled](#function-isgravjumpenabled)
            - [Function: IsTakeoffEnabled](#function-istakeoffenabled)
            - [Function: IsFightingEnabled](#function-isfightingenabled)
            - [Function: IsJournalEnabled](#function-isjournalenabled)
            - [Function: IsJumpingEnabled](#function-isjumpingenabled)
            - [Function: IsLocationDiscoveryEnabled](#function-islocationdiscoveryenabled)
            - [Function: IsLookingEnabled](#function-islookingenabled)
            - [Function: IsMenuEnabled](#function-ismenuenabled)
            - [Function: IsMovementEnabled](#function-ismovementenabled)
            - [Function: IsRunningEnabled](#function-isrunningenabled)
            - [Function: IsSprintingEnabled](#function-issprintingenabled)
            - [Function: IsZKeyEnabled](#function-iszkeyenabled)
            - [Function: IsHandscannerEnabled](#function-ishandscannerenabled)
            - [Function: IsSneakingEnabled](#function-issneakingenabled)
            - [Function: IsInventoryMenuAccessEnabled](#function-isinventorymenuaccessenabled)
            - [Function: Reset](#function-reset)
    - [Script: Utility](#script-utility)
        - [Function: CallGlobalFunction](#function-callglobalfunction)
        - [Function: CallGlobalFunctionNoWait](#function-callglobalfunctionnowait)
        - [Function: GameTimeToString](#function-gametimetostring)
        - [Function: GetCurrentGameTime](#function-getcurrentgametime)
        - [Function: GetCurrentRealTime](#function-getcurrentrealtime)
        - [Function: GetCurrentStackID](#function-getcurrentstackid)
        - [Function: IntToHex](#function-inttohex)
        - [Function: IsGameMenuPaused](#function-isgamemenupaused)
        - [Function: RandomFloat](#function-randomfloat)
        - [Function: RandomFloatsFromSeed](#function-randomfloatsfromseed)
        - [Function: RandomInt](#function-randomint)
        - [Function: RandomIntsFromSeed](#function-randomintsfromseed)
        - [Function: SetINIFloat](#function-setinifloat)
        - [Function: SetINIInt](#function-setiniint)
        - [Function: SetINIBool](#function-setinibool)
        - [Function: SetINIString](#function-setinistring)
        - [Function: SplitStringChars](#function-splitstringchars)
        - [Function: Wait](#function-wait)
        - [Function: WaitGameTime](#function-waitgametime)
        - [Function: WaitMenuPause](#function-waitmenupause)
        - [Function: CaptureFrameRate](#function-captureframerate)
        - [Function: EnterTestData](#function-entertestdata)
        - [Function: PostStartUpTimes](#function-poststartuptimes)
        - [Function: StartFrameRateCapture](#function-startframeratecapture)
        - [Function: EndFrameRateCapture](#function-endframeratecapture)
        - [Function: GetAverageFrameRate](#function-getaverageframerate)
        - [Function: GetMinFrameRate](#function-getminframerate)
        - [Function: GetMaxFrameRate](#function-getmaxframerate)
        - [Function: GetCurrentMemory](#function-getcurrentmemory)
        - [Function: GetBudgetCount](#function-getbudgetcount)
        - [Function: GetCurrentBudget](#function-getcurrentbudget)
        - [Function: GetBudgetLimit](#function-getbudgetlimit)
        - [Function: OverBudget](#function-overbudget)
        - [Function: GetBudgetName](#function-getbudgetname)
        - [Function: ExpiryDay](#function-expiryday)
        - [Function: HasExpiryDayPassed](#function-hasexpirydaypassed)
        - [Function: GetHoursUntilLocalHour](#function-gethoursuntillocalhour)
        - [Function: GetFirstPlayer](#function-getfirstplayer)
        - [Function: GetFirstNonPlayer](#function-getfirstnonplayer)


# Details

## Script: Debug
`Scriptname Debug Native DebugOnly Hidden`

Note that these functions will do nothing in release console builds

### Function: AutomatedTestLogDebug
`Function AutomatedTestLogDebug(string asMessage) native global`

Logs a debug message to the automated testing logger

### Function: AutomatedTestLogError
`Function AutomatedTestLogError(string asMessage) native global`

Logs an error message to the automated testing logger

### Function: AutomatedTestLogProgress
`Function AutomatedTestLogProgress(string asMessage) native global`

Logs a test progress message to the automated testing logger

### Function: CenterOnCell
`Function CenterOnCell(string asCellname) native global`

COC functionality

### Function: CenterOnCellAndWait
`float Function CenterOnCellAndWait(string asCellname) native global`

COC functionality

### Function: PlayerMoveToAndWait
`float Function PlayerMoveToAndWait(string asDestRef) native global`

player.moveto functionality

### Function: CloseUserLog
`Function CloseUserLog(string asLogName) native global`

Closes the specified user log

### Function: DBSendPlayerPosition
`Function DBSendPlayerPosition() native global`

Prints out the players position to the database (non-release PC and Xenon builds only)

### Function: DumpAliasData
`Function DumpAliasData(Quest akQuest) native global`

Dumps all alias fill information for the quest to the AliasDump log in Logs/Script/

### Function: DumpEventRegistrations
`Function DumpEventRegistrations(ScriptObject akScript) native global`

Dumps all event registrations for the specified script to the Papyrus log

### Function: EnableAI
`Function EnableAI(bool abEnable = true) native global`

Enable/disable AI processing

### Function: EnableCollisions
`Function EnableCollisions(bool abEnable = true) native global`

Enable/disable collision detection

### Function: EnableDetection
`Function EnableDetection(bool abEnable = true) native global`

Enable/disable AI detection

### Function: EnableMenus
`Function EnableMenus(bool abEnable = true) native global`

Enable/disable menu rendering

### Function: ExecuteConsole
`Function ExecuteConsole(string aCommand) native global`

Execute the specified console command

### Function: GetConfigName
`string Function GetConfigName() native global`

Returns the config name

### Function: GetPlatformName
`string Function GetPlatformName() native global`

Returns the platform name

### Function: GetVersionNumber
`string Function GetVersionNumber() native global`

Returns the version number string

### Function: MessageBox
`Function MessageBox(string asMessageBoxText) native global`

Displays an in-game message box

### Function: Notification
`Function Notification(string asNotificationText) native global`

Displays an in-game notification

### Function: OpenUserLog
`bool Function OpenUserLog(string asLogName) native global`

Opens a user log - fails if the log is already open

### Function: QuitGame
`Function QuitGame() native global`

Quits the game

### Function: SetGodMode
`Function SetGodMode(bool abGodMode) native global`

TGM functionality

### Function: ShowRefPosition
`Function ShowRefPosition(ObjectReference arRef) native global`

Used to add a tripod to a reference (non-release builds only)

### Function: StartScriptProfiling
`Function StartScriptProfiling(string asScriptName) native global`

Start profiing a specific script - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: StartStackProfiling
`Function StartStackProfiling() native global`

Start profiling the calling stack - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: StartStackRootProfiling
`Function StartStackRootProfiling(string asScriptName, ScriptObject akObj = None) native global`

Starts profiling all stacks that start in the specified script (and object, if any) - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: StopScriptProfiling
`Function StopScriptProfiling(string asScriptName) native global`

Stop profiling a specific script - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: StopStackProfiling
`Function StopStackProfiling() native global`

Stop profiling the calling stack - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: StopStackRootProfiling
`Function StopStackRootProfiling(string asScriptName, ScriptObject akObj = None) native global`

Stop profiling all stacks that start in the specified script (and object, if any) - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

### Function: Trace
`Function Trace(string asTextToPrint, int aiSeverity = 0) native global`

Outputs the string to the log

Severity is one of the following:

0 - Info

1 - Warning

2 - Error

### Function: TraceFunction
`Function TraceFunction(string asTextToPrint = "Tracing function on request", int aiSeverity = 0) native global`

Outputs the current function to the log, including all variable values

### Function: TraceStack
`Function TraceStack(string asTextToPrint = "Tracing stack on request", int aiSeverity = 0) native global`

Outputs the current stack to the log

### Function: TraceUser
`bool Function TraceUser(string asUserLog, string asTextToPrint, int aiSeverity = 0) native global`

Outputs the string to a user log - fails if the log hasn't been opened

### Function: TraceConditionalGlobal
`Function TraceConditionalGlobal(string TextToPrint, GlobalVariable ShowTrace) Global`

As `TraceConditional()` but checks to make sure the global exists to avoid error messages in the log

### Function: TraceConditional
`Function TraceConditional(string TextToPrint, bool ShowTrace, int Severity = 0) Global`

Suppressible Trace

As `Trace()` but takes a second parameter `bool ShowTrace` (which if false suppresses the message). Used to turn off and on traces that might be otherwise annoying.

### Function: TraceAndBox
`Function TraceAndBox(string asTextToPrint, int aiSeverity = 0) global`

A convenience function to both throw a message box AND write to the trace log, since message boxes sometimes stack in weird ways and won't show up reliably.

### Function: TraceSelf
`Function TraceSelf(ScriptObject CallingScript, string FunctionName, string StringToTrace) global`

Convenient way to trace the script name and optional function name as a prefix to the trace string

Note: always pass in `SELF` as the `CallingScript`

### Function: TraceLog
`bool Function TraceLog(ScriptObject CallingObject, string asTextToPrint, string logName, string SubLogName = "", int aiSeverity = 0, bool bShowNormalTrace = false, bool bShowWarning = false, bool bPrefixTraceWithLogNames = false, bool bPrefixTracesWithCallingObject = true) global`

## Script: Game
`Scriptname Game Native Hidden`

### Function: Function: AddAchievement
`Function AddAchievement(int aiAchievementID) native global`

Adds the specified achievement to the player's profile

### Function: AddToAvailableCrew
`bool Function AddToAvailableCrew(Actor akActor) native global`

Adds the specified actor to the player's unassigned crew list

### Function: AddPerkPoints
`Function AddPerkPoints(int aiPerkPoints) native global`

Add the specified number of perk points to the player

### Function: AddPlayerOwnedShip
`Function AddPlayerOwnedShip(SpaceshipReference arRef) native global`

Add the specified spaceship to the player's owned ships

### Function: AdvanceSkill
`Function AdvanceSkill(string asSkillName, float afMagnitude) native global`

Advance the given skill on the player by the provided amount of skill usage

### Function: AreHostileActorsNear
`bool Function AreHostileActorsNear() native global`

Check if hostile actors are near

### Function: ClearPrison
`Function ClearPrison() native global`

Clears the prison variables on the player

### Function: ClearTempEffects
`Function ClearTempEffects() native global`

Clears temp effects from game

### Function: Error
`Function Error(string asMessage) native global betaOnly`

Issue an error with stack trace to the script log and warning system

### Function: FadeOutGame
`Function FadeOutGame(bool abFadingOut, bool abBlackFade, float afSecsBeforeFade, float afFadeDuration, bool abStayFaded = false) native global`

Fades out the game to black, or vice versa

### Function: FastTravel
`Function FastTravel(ObjectReference akDestination) native global`

Fast-travels the player to the specified object's location

### Function: FindClosestReferenceOfType
`ObjectReference Function FindClosestReferenceOfType(Form arBaseObject, float afX, float afY, float afZ, float afRadius) native global`

Finds the closest reference of a given base object within a given radius of a location

### Function: FindRandomReferenceOfType
`ObjectReference Function FindRandomReferenceOfType(Form arBaseObject, float afX, float afY, float afZ, float afRadius) native global`

Finds a random reference of a given base object within a given radius of a location

### Function: FindClosestReferenceOfAnyTypeInList
`ObjectReference Function FindClosestReferenceOfAnyTypeInList(FormList arBaseObjects, float afX, float afY, float afZ, float afRadius) native global`

Finds the closest reference of any base object in the list within a given radius of a location

### Function: FindRandomReferenceOfAnyTypeInList
`ObjectReference Function FindRandomReferenceOfAnyTypeInList(FormList arBaseObjects, float afX, float afY, float afZ, float afRadius) native global`

Finds a random reference of a any base object in the list within a given radius of a location

### Function: FindClosestReferenceOfTypeFromRef
`ObjectReference Function FindClosestReferenceOfTypeFromRef(Form arBaseObject, ObjectReference arCenter, float afRadius) global`

Finds the closest reference of a given base object within a given radius of a reference

### Function: FindRandomReferenceOfTypeFromRef
`ObjectReference Function FindRandomReferenceOfTypeFromRef(Form arBaseObject, ObjectReference arCenter, float afRadius) global`

Finds a random reference of a given base object within a given radius of a reference

### Function: FindClosestReferenceOfAnyTypeInListFromRef
`ObjectReference Function FindClosestReferenceOfAnyTypeInListFromRef(FormList arBaseObjects, ObjectReference arCenter, float afRadius) global`

Finds the closest reference of a given base object within a given radius of a reference

### Function: FindRandomReferenceOfAnyTypeInListFromRef
`ObjectReference Function FindRandomReferenceOfAnyTypeInListFromRef(FormList arBaseObjects, ObjectReference arCenter, float afRadius) global`

Finds a random reference of a given base object within a given radius of a reference

### Function: FindClosestActor
`Actor Function FindClosestActor(float afX, float afY, float afZ, float afRadius) native global`

Finds the closest actor within a given radius of a location (may return dead actors)

### Function: FindClosestLivingActor
`Actor Function FindClosestLivingActor(float afX, float afY, float afZ, float afRadius) native global`

Finds the closest living actor within a given radius of a location

### Function: FindRandomActor
`Actor Function FindRandomActor(float afX, float afY, float afZ, float afRadius) native global`

Finds a random actor within a given radius of a location (may return dead actors)

### Function: FindRandomLivingActor
`Actor Function FindRandomLivingActor(float afX, float afY, float afZ, float afRadius) native global`

Finds a random living actor within a given radius of a location

### Function: FindClosestActorFromRef
`Actor Function FindClosestActorFromRef(ObjectReference arCenter, float afRadius) global`

Finds the closest actor within a given radius of a reference (may return dead actors)

### Function: FindClosestLivingActorFromRef
`Actor Function FindClosestLivingActorFromRef(ObjectReference arCenter, float afRadius) global`

Finds the closest living actor within a given radius of a reference

### Function: FindRandomActorFromRef
`Actor Function FindRandomActorFromRef(ObjectReference arCenter, float afRadius) global`

Finds a random actor within a given radius of a reference (may return dead actors)

### Function: FindRandomLivingActorFromRef
`Actor Function FindRandomLivingActorFromRef(ObjectReference arCenter, float afRadius) global`

Finds a random living actor within a given radius of a reference

### Function: ForceDisableSSRDirLight
`Function ForceDisableSSRDirLight( bool abDisableSSR, bool abDisableDirLight ) native global`

Disable SSR, and/or directional lighting. Note: disable state reset after 240 frames if this function is not continually called.

### Function: ForceThirdPerson
`Function ForceThirdPerson() native global`

Make the player got to 3rd person camera mode

### Function: ForceFirstPerson
`Function ForceFirstPerson() native global`

Make the player got to 1st person camera mode

### Function: GetXPForLevel
`int Function GetXPForLevel(int auiLevel) native global`

Return the total amount of XP required to get to the particular level (not the gap between two levels)

### Function: ShowFirstPersonGeometry
`Function ShowFirstPersonGeometry( bool abShow = true ) native global`

Show the players first person geometry.

### Function: ShowAllMapMarkers
`Function ShowAllMapMarkers( ) native global`

Show all the map markers on the world map.

### Function: GameplayAutomatedTestComplete
`Function GameplayAutomatedTestComplete( bool abSuccessful ) native global DebugOnly`

Tell the code that the gameplay automated test has been completed.

### Function: GetAggressionAV
`ActorValue Function GetAggressionAV() native global`

Get the Aggression Actor Value

### Function: GetAgilityAV
`ActorValue Function GetAgilityAV() native global`

Get the Agility Actor Value

### Function: GetAllLocations
`Location[] Function GetAllLocations() native global`

Returns a list of all Locations

### Function: GetMatchingLocations
`Location[] function GetMatchingLocations(Location ParentLocation = none, keyword[] WantedKeywords = none, keyword[] UnwantedKeywords = none, LocationRefType[] WantedRefTypes = none, LocationRefType[] UnwantedRefTypes = none,  bool MustFindAllWantedKeywords = true, bool MustNotFindAnyUnwantedKeywords = true, bool MustFindAllWantedRefTypes = true, bool MustNotFindAnyUnwantedRefTypes = true, int LimitOfLocationsToReturn = 0) Global native`

 Returns a list of locations matching the following criteria

`ParentLocation` - if not none, returns only locations which have this as a parent location

`WantedKeywords` - if not empty, locations must have these keywords

`UnwantedKeywords` - if not empty, locations must not have these keywords

`WantedRefTypes` - if not empty, locations must have references with these LocationRefTypes

`UnwantedRefTypes` - if not empty, locations must not have these RefTypes

`MustFindAllWantedKeywords` - if true, locations must have ALL of the keywords. If false, location must have AT LEAST ONE of the keywords

`MustNotFindAnyUnwantedKeywords` - if true, locations must not have ANY of the keywords. If false, location must not have ALL of the keywords present at the same time

`MustFindAllWantedRefTypes` - if true, locations must have ALL of the RefTypes. If false, location must have AT LEAST ONE of the RefTypes

`MustNotFindAnyUnwantedRefTypes` - if true, locations must not have ANY of the RefTypes. If false, location must not have ALL of the RefTypes present at the same time

`LimitOfLocationsToReturn` - if > 0, randomly select this many locations to return. If <= 0, return all matching locations

### Function: GetMatchingLocation
`Location function GetMatchingLocation(Location ParentLocation = none, keyword[] WantedKeywords = none, keyword[] UnwantedKeywords = none, LocationRefType[] WantedRefTypes = none, LocationRefType[] UnwantedRefTypes = none,  bool MustFindAllWantedKeywords = true, bool MustNotFindAnyUnwantedKeywords = true, bool MustFindAllWantedRefTypes = true, bool MustNotFindAnyUnwantedRefTypes = true) Global`

 Returns a location matching the following criteria

`ParentLocation` - if not none, returns only locations which have this as a parent location

`WantedKeywords` - if not empty, locations must have these keywords

`UnwantedKeywords` - if not empty, locations must not have these keywords

`WantedRefTypes` - if not empty, locations must have references with these LocationRefTypes

`UnwantedRefTypes` - if not empty, locations must not have these RefTypes

`MustFindAllWantedKeywords` - if true, locations must have ALL of the keywords. If false, location must have AT LEAST ONE of the keywords

`MustNotFindAnyUnwantedKeywords` - if true, locations must not have ANY of the keywords. If false, location must not have ALL of the keywords present at the same time

`MustFindAllWantedRefTypes` - if true, locations must have ALL of the RefTypes. If false, location must have AT LEAST ONE of the RefTypes

`MustNotFindAnyUnwantedRefTypes` - if true, locations must not have ANY of the RefTypes. If false, location must not have ALL of the RefTypes present at the same time

### Function: GetCameraHeadingAngle
`float Function GetCameraHeadingAngle(ObjectReference akTarget) native global`

Gets the angle between the camera's heading and the target object in degrees - in the range from `-180` to `180`

### Function: GetCaps
`MiscObject Function GetCaps() global`

Returns the caps misc item

### Function: GetCredits
`MiscObject Function GetCredits() global`

### Function: GetCharismaAV
`ActorValue Function GetCharismaAV() native global`

Get the Charisma Actor Value

### Function: GetConfidenceAV
`ActorValue Function GetConfidenceAV() native global`

Get the Confidence Actor Value

### Function: GetDieRoll
`int Function GetDieRoll(int MinResult = 1, int NumberOfSides = 100, int DebugDieRoll = -1) global`

Get a die roll result

### Function: GetDieRollSuccess
`bool Function GetDieRollSuccess(int Chance, int MinResult = 1, int NumberOfSides = 100, int DebugDieRoll = -1, int ForcedDieRoll = -1) global`

Get if a die roll result was a success

### Function: GetDifficulty
`int Function GetDifficulty() native global`

Returns the game's current difficulty

Type is as follows:

0 - Very Easy

1 - Easy

2 - Normal

3 - Hard

4 - Very Hard

5 - Survival w/ Hardcore

### Function: GetEnduranceAV
`ActorValue Function GetEnduranceAV() native global`

Get the Endurance Actor Value

### Function: GetForm
`Form Function GetForm(int aiFormID) native global`

Returns the form specified by the ID

### Function: GetFormFromFile
`Form Function GetFormFromFile(int aiFormID, string asFilename) native global`

Returns the form specified by the ID originating in the given file

### Function: GetGameSettingFloat
`float Function GetGameSettingFloat(string asGameSetting) native global`

Obtains the value of a float game setting

### Function: GetGameSettingInt
`int Function GetGameSettingInt(string asGameSetting) native global`

Obtains the value of an int game setting

### Function: GetGameSettingString
`string Function GetGameSettingString(string asGameSetting) native global`

Obtains the value of a string game setting

### Function: GetGameSettingUInt
`int Function GetGameSettingUInt(string asGameSetting) native global`

Obtains the value of an unsigned int game setting

### Function: GetGameSettingBool
`bool Function GetGameSettingBool(string asGameSetting) native global`

Obtains the value of a bool game setting

### Function: GetHealthAV
`ActorValue Function GetHealthAV() native global`

Get the Health Actor Value

### Function: GetIntelligenceAV
`ActorValue Function GetIntelligenceAV() native global`

Get the Intelligence Actor Value

### Function: GetLuckAV
`ActorValue Function GetLuckAV() native global`

Get the Luck Actor Value

### Function: GetInvulnerableAV
`ActorValue Function GetInvulnerableAV() native global`

Get the Invulnerable Actor Value

### Function: GetPerceptionAV
`ActorValue Function GetPerceptionAV() native global`

Get the Perception Actor Value

### Function: GetPlayer
`Actor Function GetPlayer() native global`

Returns the player actor

### Function: GetPlayerActiveQuests
`Quest[] Function GetPlayerActiveQuests() native global`

Returns a list of quests that are active on the player

### Function: GetPlayerActiveDialogueUnsaidInfo
`int[] Function GetPlayerActiveDialogueUnsaidInfo() native global`

Returns an array of how many unsaid topics are tied to each dialogue option in the active conversation

### Function: GetPlayerFollowers
`Actor[] Function GetPlayerFollowers( ) native global`

Returns a list of actors that are following the player (including both those running

a Follow procedure and those flagged by their package to be treated as followers).

### Function: GetPlayerLevel
`int Function GetPlayerLevel() global`

Returns the player's level

### Function: GetPlayerGrabbedRef
`ObjectReference Function GetPlayerGrabbedRef() native global`

Returns the reference the player is currently grabbing

### Function: GetPlayerRadioFrequency
`float Function GetPlayerRadioFrequency() native global`

Returns the current frequency setting of the player's radio

### Function: GetPlayersLastRiddenHorse
`Actor Function GetPlayersLastRiddenHorse() native global`

Returns the horse last ridden by the player

### Function: GetRealHoursPassed
`float Function GetRealHoursPassed() native global`

Returns the number of days spent in play

### Function: GetSuspiciousAV
`ActorValue Function GetSuspiciousAV() native global`

Get the Suspicious Actor Value

### Function: GetStrengthAV
`ActorValue Function GetStrengthAV() native global`

Get the Strength Actor Value

### Function: GivePlayerCaps
`Function GivePlayerCaps(int nCaps) global`

Adds a specified amount of caps to the player

### Function: HideContrabandScanWarning
`Function HideContrabandScanWarning(bool abSkipCompletionAnim = false, bool abWasDetectionEvaded = false) native global`

Hides the Contraband Scan Warning, skipping or completing the scan as a success or failure.

If `abSkipCompletionAnim` is `true`, `abWasDetectionEvaded` will be ignored.

### Function: HideHudMenus
`Function HideHudMenus() native global`

Hides the hud and spaceship hud menus.

### Function: RemovePlayerCaps
`Function RemovePlayerCaps(int nCaps) global`

Removes a specified amount of caps from the player

### Function: IncrementSkill
`Function IncrementSkill(ActorValue akActorValue, int aiCount = 1) native global`

Increment the given skill on the player by the given number of points

### Function: IncrementStat
`Function IncrementStat(string asStatName, int aiModAmount = 1) native global`

Modifies the specified MiscStat by the given amount.

### Function: IsActivateControlsEnabled
`bool Function IsActivateControlsEnabled() native global`

Are the activation controls enabled?

### Function: IsAutomatedTestControllingPlayerInProgress
`bool Function IsAutomatedTestControllingPlayerInProgress() native global DebugOnly`

Is there an automated test controlling the player (bot) running currently?

### Function: IsVATSControlsEnabled
`bool Function IsVATSControlsEnabled() native global`

Are the VATS controls enabled?

### Function: IsVATSPlaybackActive
`bool Function IsVATSPlaybackActive() native global`

Is VATS playback active?

### Function: IsCamSwitchControlsEnabled
`bool Function IsCamSwitchControlsEnabled() native global`

Are the camera switch controls enabled?

### Function: IsFarTravelControlsEnabled
`bool Function IsFarTravelControlsEnabled() native global`

Is ship far travel enabled?

### Function: IsFastTravelControlsEnabled
`bool Function IsFastTravelControlsEnabled() native global`

Is fast travel controls enabled? Returns `false` if `EnableFastTravel(false)` has been called

### Function: IsFastTravelEnabled
`bool Function IsFastTravelEnabled() native global`

Is fast travel enabled?

### Function: IsFavoritesControlsEnabled
`bool Function IsFavoritesControlsEnabled() native global`

Is favorites menu enabled?

### Function: IsGravJumpControlsEnabled
`bool Function IsGravJumpControlsEnabled() native global`

Is ship grav jump enabled?

### Function: IsGuardPursuingPlayer
`bool Function IsGuardPursuingPlayer() native global`

are any guards pursuing the player for crime?

### Function: IsTakeoffControlsEnabled
`bool Function IsTakeoffControlsEnabled() native global`

Is ship takeoff enabled?

### Function: IsFightingControlsEnabled
`bool Function IsFightingControlsEnabled() native global`

Are the fighting controls enabled?

### Function: IsJournalControlsEnabled
`bool Function IsJournalControlsEnabled() native global`

Are the journal menu controls enabled?

### Function: IsJumpingControlsEnabled
`bool Function IsJumpingControlsEnabled() native global`

Are the jumping controls enabled? (Note: Movement also enables/disables jumping)

### Function: IsLookingControlsEnabled
`bool Function IsLookingControlsEnabled() native global`

Are the looking controls enabled?

### Function: IsMenuControlsEnabled
`bool Function IsMenuControlsEnabled() native global`

Are the menu controls enabled?

### Function: IsMovementControlsEnabled
`bool Function IsMovementControlsEnabled() native global`

Are the movement controls enabled?

### Function: IsPluginInstalled
`bool Function IsPluginInstalled(string asName) native global`

Is the specified plugin (esm or esp) installed?

### Function: IsPlayerInDialogue
`bool Function IsPlayerInDialogue() native global`

Is the player currently considered in dialogue?

### Function: IsPlayerInMessageBox
`bool Function IsPlayerInMessageBox() native global`

Is the player currently being displayed a message box?

### Function: IsPlayerInRadioRange
`bool Function IsPlayerInRadioRange(float afFrequency) native global`

Is the player within the outer radius of a transmitter using the given frequency?

### Function: IsPlayerListening
`bool Function IsPlayerListening(float afFrequency) native global`

Is the player actively listening to a transmitter using the given frequency.

(Pipboy is on, set to a frequency that would receive the transmission, and within the transmitter's outer radius.)

### Function: IsPlayerLoitering
`bool Function IsPlayerLoitering() native global`

Is the player loitering

### Function: IsPlayerSpaceshipOwner
`bool Function IsPlayerSpaceshipOwner(SpaceshipReference arRef) native global`

Is the player an owner of this spaceship reference

### Function: IsPlayerRadioOn
`bool Function IsPlayerRadioOn() native global`

Is the player's radio currently on?

### Function: IsResearchComplete
`bool Function IsResearchComplete( ResearchProject akResearchProject ) native global`

has the player completed this research project

### Function: IsSneakingControlsEnabled
`bool Function IsSneakingControlsEnabled() native global`

Are the sneaking controls enabled?

### Function: PassTime
`Function PassTime(int aiHours) native global`

Pass time as if the player has waited the given number of hours.

### Function: PlayBink
`Function PlayBink(string asFileName, bool abInterruptible = false, bool abMuteAudio = true, bool abMuteMusic = true, bool abLetterbox = true, bool abIsNewGameBink = false ) native global`

Plays a bink video - does not return until bink has finished, use with care!

### Function: PlayBinkNoWait
`Function PlayBinkNoWait(string asFileName, bool abInterruptible = false, bool abMuteAudio = true, bool abMuteMusic = true, bool abLetterbox = true, bool abIsNewGameBink = false, bool aPlayDuringLoadingScreen = false) native global`

Plays a bink video, use with care!

### Function: PrecacheCharGen
`Function PrecacheCharGen() native global`

Precaches character gen data.

### Function: PrecacheCharGenClear
`Function PrecacheCharGenClear() native global`

Clears Precached character gen data.

### Function: PopPlayerTo
`bool Function PopPlayerTo(ObjectReference akTarget, float afXOffset = 0.0, float afYOffset = 0.0, float afZOffset = 0.0, bool abMatchRotation = true, bool abCheckForCollision = false) native global`

Pops the player to the location of the target without any load or screen fade. Note that the target reference must be in the same cell as the player.

If you have to move the player to a reference in another cell, use `MoveTo` instead.

### Function: QueryStat
`int Function QueryStat(string asStat) native global`

Queries the given stat and returns its value

### Function: QuitToMainMenu
`Function QuitToMainMenu() native global`

Forces the game back to the main menu

### Function: RemoveFromAvailableCrew
`Function RemoveFromAvailableCrew(Actor akActor) native global`

Removes the specified actor from the player's list of available crew members.

### Function: RemovePlayerOwnedShip
`bool Function RemovePlayerOwnedShip(SpaceshipReference arRef) native global`

Remove the specified spaceship from the player's owned ships

### Function: RequestAutoSave
`Function RequestAutoSave() native global`

Request that an auto-save be made

### Function: RequestDialogueSkip
`Function RequestDialogueSkip() native global`

Request that the dialogue menu skips the current line of dialogue

### Function: RequestDialogueExit
`Function RequestDialogueExit() native global`

Request that the dialogue menu exits if possible

### Function: RequestDialogueSelect
`Function RequestDialogueSelect(int aiIndex) native global`

Request to select a dialogue option

### Function: RequestGameplayBotState
`Function RequestGameplayBotState(ObjectReference arRef, int aiState) native global`

Request to start a state with the target reference

### Function: RequestMessageBoxSelect
`Function RequestMessageBoxSelect(int aiIndex) native global`

Request to select a messagebox option

### Function: RequestHUDRolloverRefresh
`Function RequestHUDRolloverRefresh() native global`

Request that the HUD's rollover refresh itself

### Function: RequestModel
`Function RequestModel(string asModelName) native global`

Requests the specified model

### Function: RequestSave
`Function RequestSave() native global`

Request that a normal save be made

### Function: RequestSaveByName
`Function RequestSaveByName(string asSaveName) native global DebugOnly`

Request that a save with a specific name be made

### Function: CreateStarbornGame
`Function CreateStarbornGame() native global`

Request that the game resets into NG+ with the current player character

### Function: RewardPlayerXP
`Function RewardPlayerXP(int auiXPAmount, bool abDirect = false) native global`

Rewards the player with XP, if direct is true, then will ignore various XP adjustments like entry points and intelligence

### Function: ServeTime
`Function ServeTime() native global`

Has the player serve their prison time

### Function: SetCameraTarget
`Function SetCameraTarget(Actor arTarget) native global`

Sets the camera target actor

### Function: SetCharGenHUDMode
`Function SetCharGenHUDMode(int aiCGHUDMode) native global`

Sets or clears CharGen-specific HUD modes.

### Function: SetHandscannerDistortionLevel
`Function SetHandscannerDistortionLevel(int aLevel) native global`

Sets the distortion level on the handscanner (0-3)

### Function: SetInChargen
`Function SetInChargen(bool abDisableSaving, bool abDisableWaiting, bool abShowControlsDisabledMessage) native global`

Informs the game whether we are in CharGen or not

### Function: SetPlayerAIDriven
`Function SetPlayerAIDriven(bool abAIDriven = true) native global`

Enables or disables the AI driven flag on Player

### Function: SetPlayerOnElevator
`Function SetPlayerOnElevator(bool abOnElevator= true) native global`

Enables or disables the Player on Elevator flag

### Function: TrySetPlayerHomeSpaceShip
`bool Function TrySetPlayerHomeSpaceShip(ObjectReference akHomeShip) native global`

Attempts to set the player's home ship

### Function: GetPlayerHomeSpaceShip
`SpaceshipReference Function GetPlayerHomeSpaceShip() native global`

Gets the home ship of the player

### Function: GetPlayerOwnedShips
`SpaceshipReference[] Function GetPlayerOwnedShips() native global`

Gets spaceships the player owns

### Function: SetPlayerRadioFrequency
`Function SetPlayerRadioFrequency(float afFrequency) native global`

Sets the player's radio's current frequency

### Function: SetPlayerReportCrime
`Function SetPlayerReportCrime(bool abReportCrime = true) native global`

Enables or disables  crime reporting on Player

### Function: SetSittingRotation
`Function SetSittingRotation(float afValue) native global`

Set the players sitting camera rotation - in degrees, offset from the standard angle.

### Function: ShakeCamera
`Function ShakeCamera(ObjectReference akSource = None, float afStrength = 0.5, float afDuration = 0.0) native global`

Shakes the object from the location of the passed-in object. If none, it will shake the camera from the player's location.

Strength is clamped from 0 to 1

Duration in seconds. By default (0.0) use the game setting.

### Function: ShakeController
`Function ShakeController(float afSmallMotorStrength, float afBigMotorStreangth, float afDuration) native global`

Shakes the controller for the specified length of time (in seconds). The strength values are clamped from 0 to 1

### Function: SetLocalTime
`Function SetLocalTime(float afLocalTime) native global`

Rotates the current planet such that the local time will match the specified time

### Function: GetLocalTime
`float Function GetLocalTime() native global`

Get the local time in normalized 24-hour day scale for this planet

### Function: ShowContrabandScanWarning
`Function ShowContrabandScanWarning(int aiChanceToEvadeDetection, bool abScanInProgress = false) native global`

Shows the Contraband Scan Warning.

`aiChanceToEvadeDetection`: an integer representing the percent to evade detection.

`abScanInProgress`: a boolean that specifies whether a security scan is in progress.

### Function: ShowCustomWatchAlert
`Function ShowCustomWatchAlert(string aAnimName) native global`

Shows a custom watch animation on the HUD watch

### Function: ShowFatigueWarningOnHUD
`Function ShowFatigueWarningOnHUD() native global`

Causes the Fatigue Warning to show on the HUD

### Function: ShowMissionBoardMenu
`Function ShowMissionBoardMenu(keyword akFilterByKeyword = None, int iFaction = -1) native global`

Opens the mission board menu with an optional keyword parameter to filter the list

### Function: ShowRaceMenu
`Function ShowRaceMenu( ObjectReference akMenuTarget = None, int uiMode = 0, ObjectReference akMenuSpouseFemale = None, ObjectReference akMenuSpouseMale = None, ObjectReference akVendor = None ) native global`

Displays the race/sex menu

### Function: ShowGalaxyStarMapMenu
`Function ShowGalaxyStarMapMenu() native global`

Shows the Galaxy Star Map menu.

### Function: ShowTitleSequenceMenu
`Function ShowTitleSequenceMenu() native global`

### Function: HideTitleSequenceMenu
`Function HideTitleSequenceMenu() native global`

### Function: StartTitleSequence
`Function StartTitleSequence(string asSequenceName) native global`

### Function: TriggerScreenBlood
`Function TriggerScreenBlood(int aiValue) native global`

Trigger screen blood with the given count

### Function: PlayEventCamera
`Function PlayEventCamera(CameraShot akCamera, ObjectReference akRef) native global`

Play an event camera

### Function: StartDialogueCameraOrCenterOnTarget
`Function StartDialogueCameraOrCenterOnTarget(ObjectReference akCameraTarget = None) native global`

start dialogue camera if in third person or in dialogue camera or swing the camera to speaker if in 1st

### Function: StopDialogueCamera
`Function StopDialogueCamera(bool abConsiderResume = false, bool abSwitchingTo1stP = false) native global`

Stop dialogue camera

### Function: TurnPlayerRadioOn
`Function TurnPlayerRadioOn(bool abRadioOn = true) native global`

Turns on/off the player's radio

### Function: UsingGamepad
`bool Function UsingGamepad() native global`

Returns true if we're using a gamepad

### Function: Warning
`Function Warning(string asMessage) native global betaOnly`

Issue a warning to the script log and warning system

## Script: Math
`Scriptname Math Native Hidden`

### Function: abs
float Function abs(float afValue) global native

Calculates the absolute value of the passed in value - N for N, and N for (-N)

### Function: acos
`float Function acos(float afValue) global native`

Calculates the arccosine of the passed in value, returning degrees

### Function: asin
`float Function asin(float afValue) global native`

Calculates the arcsine of the passed in value, returning degrees

### Function: atan
`float Function atan(float afValue) global native`

Calculates the arctangent of the passed in value, returning degrees

### Function: Ceiling
`int Function Ceiling(float afValue) global native`

Calculates the ceiling of the passed in value - the smallest integer greater than or equal to the value

### Function: cos
`float Function cos(float afValue) global native`

Calculates the cosine of the passed in value (in degrees)

### Function: DegreesToRadians
`float Function DegreesToRadians(float afDegrees) global native`

Converts degrees to radians

### Function: Floor
`int Function Floor(float afValue) global native`

Calculates the floor of the passed in value - the largest integer less than or equal to the value

### Function: pow
`float Function pow(float x, float y) global native`

Calculates x raised to the y power

### Function: RadiansToDegrees
`float Function RadiansToDegrees(float afRadians) global native`

Converts radians to degrees

### Function: sin
`float Function sin(float afValue) global native`

Calculates the sine of the passed in value (in degrees)

### Function: sqrt
`float Function sqrt(float afValue) global native`

Calculate the square root of the passed in value

### Function: tan
`float Function tan(float afValue) global native`

Calculates the tangent of the passed in value (in degrees)

### Function: Max
`float Function Max(float afValue1, float afValue2) global`

return the max of the two numbers

### Function: Min
`float Function Min(float afValue1, float afValue2) global`

return the min of the two numbers

### Function: Clamp
`float Function Clamp(float ValueToClamp, float afValueMin, float afValueMax) global`

return clamped value

### Function: Normalize
`float Function Normalize(float afValue, float afMin, float afMax) global`

return a normalized value between 0 and 1

### Function: Round
`int Function Round(float afValueToRound) global`

rounds away from zero if decimal part is >= 0.5 otherwise rounds towards zero

### Function: ExtractDigit
`int Function ExtractDigit(int number, int position, int NonExistentDigit = -1) global`

extracts the value of a number at a particular position (0-based, one's place is 0)

examples:

`ExtractDigit(567, 0) == 7`

`ExtractDigit(567, 1) == 6`

`ExtractDigit(567, 2) == 5`

`ExtractDigit(567, 999) == -1`

`ExtractDigit(567, 999, 0) == 0`

### Function: HoursAsDays
`float Function HoursAsDays(float afHours) global`

return a number days for a number of hours - useful for doing math with `GameDaysPassed`, etc.

### Function: MinutesAsDays
`float Function MinutesAsDays(float afMinutes) global`

return a number days for a number of minutes - useful for doing math with `GameDaysPassed`, etc.

### Function: SecondsAsDays
`float Function SecondsAsDays(float afSeconds) global`

return a number of days for a number of seconds - useful for doing math with `GameDaysPassed`, etc.

### Function: DaysAsHours
`float Function DaysAsHours(float afDays) global`

return a number of hours for a number of days - useful for doing math with `GameDaysPassed`, etc.

### Function: DaysAsMinutes
`float Function DaysAsMinutes(float afDays) global`

return a number of Minutes for a number of days - useful for doing math with `GameDaysPassed`, etc.

### Function: DaysAsSeconds
`float Function DaysAsSeconds(float afDays) global`

return a number of Seconds for a number of days - useful for doing math with `GameDaysPassed`, etc.

## Script: ScriptObject
`Scriptname ScriptObject Native Hidden`

### Event: OnActorValueChanged
`Event OnActorValueChanged(ObjectReference akObjRef, ActorValue akActorValue)`

Event called when an actor value changed for a specified actor and actor value - must register for this event.

### Event: OnActorValueGreaterThan
`Event OnActorValueGreaterThan(ObjectReference akObjRef, ActorValue akActorValue)`

Event called when an actor value changed for a specified actor and actor value to a value greater than the registration compare value

Must register for this event. Must also re-register everytime it is called.

### Event: OnActorValueLessThan
`Event OnActorValueLessThan(ObjectReference akObjRef, ActorValue akActorValue)`

Event called when an actor value changed for a specified actor and actor value to a value less than the registration compare value

Must register for this event. Must also re-register everytime it is called.

### Event: OnAffinityEventSent
`Event OnAffinityEventSent(AffinityEvent akAffinityEvent, ObjectReference akTarget)`

Received when an affinity event is run (after registering)

### Event: OnAnimationEvent
`Event OnAnimationEvent(ObjectReference akSource, string asEventName)`

Animation event, sent when an object we are listening to hits one of the events we are listening for

### Event: OnAnimationEventUnregistered
`Event OnAnimationEventUnregistered(ObjectReference akSource, string asEventName)`

Event sent when you have been unregistered from receiving an animation event because the target object's animation graph has been unloaded

### Event: OnBeginState
`Event OnBeginState(string asOldState)`

Event called after the script's state changes - passing in the old state

Not called on auto states when the script is first initialized

### Event: OnChallengeCompleted
`Event OnChallengeCompleted(ObjectReference akOwner, Challenge akChallenge)`

Event called when a challenge is completed

### Event: OnDistanceLessThan
`Event OnDistanceLessThan(ObjectReference akObj1, ObjectReference akObj2, float afDistance, int aiEventID)`

Distance event - sent when the two objects are less then the registered distance apart.

Obj1 and Obj2 are interchangable.

check the event ID to make sure it's the event you're expecting

### Event: OnDistanceGreaterThan
`Event OnDistanceGreaterThan(ObjectReference akObj1, ObjectReference akObj2, float afDistance, int aiEventID)`

Distance event - sent when the two objects are greater then the registered distance apart.

Obj1 and Obj2 are interchangable.

check the event ID to make sure it's the event you're expecting

### Event: OnEndState
`Event OnEndState(string asNewState)`

Event called before the script's state changes - passing in the new state

### Event: OnGainLOS
`Event OnGainLOS(ObjectReference akViewer, ObjectReference akTarget)`

LOS event, sent whenever the viewer first sees the target (after registering)

### Event: OnHit
`Event OnHit(ObjectReference akTarget, ObjectReference akAggressor, Form akSource, Projectile akProjectile, bool abPowerAttack, bool abSneakAttack, bool abBashAttack, bool abHitBlocked, string asMaterialName)`

Event received when the target is hit by a source (weapon, spell, explosion) or projectile attack (after registering)

### Event: OnInit
`Event OnInit()`

Event sent as soon as all of the scripts properties have received a value, and before any other event can be received. This should be used to set up any internal variables you have, but keep in mind that the world may not exist or be completely loaded yet.

### Event: OnLostLOS
`Event OnLostLOS(ObjectReference akViewer, ObjectReference akTarget)`

Lost LOS event, sent whenever the viewer first loses sight of the target (after registering)

### Event: OnMagicEffectApply
`Event OnMagicEffectApply(ObjectReference akTarget, ObjectReference akCaster, MagicEffect akEffect)`

Event received when a magic affect is being applied to the target (after registering)

### Event: OnMenuOpenCloseEvent
`Event OnMenuOpenCloseEvent(string asMenuName, bool abOpening)`

Event received when a menu opens/closes

### Event: OnPlayerFastTravel
`Event OnPlayerFastTravel()`

Received when the player fast travels(after registering)

### Event: OnPlayerSleepStart
`Event OnPlayerSleepStart(float afSleepStartTime, float afDesiredSleepEndTime, ObjectReference akBed)`

Received when the player sleeps. Start and desired end time are in game time days (after registering)

### Event: OnPlayerSleepStop
`Event OnPlayerSleepStop(bool abInterrupted, ObjectReference akBed)`

Received when the player stops sleeping - whether naturally or interrupted (after registering)

### Event: OnPlayerTeleport
`Event OnPlayerTeleport()`

Received when the player teleports (load door, fast travel, moveto) (after registering)

### Event: OnPlayerWaitStart
`Event OnPlayerWaitStart(float afWaitStartTime, float afDesiredWaitEndTime)`

Received when the player waits. Start and desired end time are in game time days (after registering)

### Event: OnPlayerWaitStop
`Event OnPlayerWaitStop(bool abInterrupted)`

Received when the player stops waiting - whether naturally or interrupted (after registering)

### Event: OnRadiationDamage
`Event OnRadiationDamage(ObjectReference akTarget, bool abIngested)`

Event received when a target takes radiation damage

### Event: OnTimer
`Event OnTimer(int aiTimerID)`

Timer event, sent when a timer on this script expires. The ID of the expired timer is passed in as the parameter. This event is sent only once for each timer that expires.

### Event: OnTimerGameTime
`Event OnTimerGameTime(int aiTimerID)`

Timer event, sent when a game-time timer on this script expires. The ID of the expired timer is passed in as the parameter. This event is sent only once for each timer that expires.

### Event: OnTrackedStatsEvent
`Event OnTrackedStatsEvent(string arStatName, int aiStatValue)`

Event received when a tracked stat is updated for the player

### Event: OnStarmapTargetSelectEvent
`Event OnStarmapTargetSelectEvent(Location aSite)`

Event sent from the Starmap to cue dialogue

### Event: OnPlanetSiteSelectEvent
`Event OnPlanetSiteSelectEvent(Location aSite)`

Event sent from the PlanetLandingSiteSelectMenu to cue dialogue

### Event: OnTutorialEvent
`Event OnTutorialEvent(String asEventName, Message aMessage)`

Occurrence of a tutorial-related event

### Event: OnGameplayOptionChanged
`Event OnGameplayOptionChanged(GameplayOption[] aChangedOptions)`

Occurrence of a GameplayOptionChanged event from the settings menu

### Function: AddInventoryEventFilter
`Function AddInventoryEventFilter(Form akFilter) native protected selfonly`

Add an inventory event filter to this effect. Item added/removed events matching the specified form (or in the specified form list) will now be let through. A "None" filter will let everything through.

Objects without filters CANNOT receive inventory add/remove events!

### Function: CallFunction
`Var Function CallFunction(string asFuncName, Var[] aParams) native`

Calls a member function on this script specified by name. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function is not valid or doesn't exist on the object

### Function: CallFunctionNoWait
`Function CallFunctionNoWait(string asFuncName, Var[] aParams) native`

Calls a member function on this script without waiting for it to return. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function is not valid or doesn't exist on the object

### Function: CancelTimer
`Function CancelTimer(int aiTimerID = 0) native protected selfonly`

Cancels a pending timer on this script with the specified ID

### Function: CancelTimerGameTime
`Function CancelTimerGameTime(int aiTimerID = 0) native protected selfonly`

Cancels a pending game-time timer on this script with the specified ID

### Function: GetPropertyValue
`Var Function GetPropertyValue(string asPropertyName) native`

Gets the value of a property on this script specified by name. Note that the compiler cannot check that the property exists. Will error if the property doesn't exist on the object, or is write-only

### Function: GetState
`string Function GetState() protected selfonly`

Obtains the script's current state

### Function: GotoState
`Function GotoState(string asNewState) protected selfonly`

Sets the script's current state, calling the appropriate end/begin state events

### Function: CastAs
`ScriptObject Function CastAs(string asScriptName) native`

Attempts to cast this object as the specified script. The compiler won't type check this cast, and the cast may fail. But this will allow you to point at the specific script you want without adding a dependency on said script (for when it is part of a mod or DLC that the user may not have installed). If the type doesn't exist or the cast fails it will return None

### Function: PauseTimer
`Function PauseTimer(int aiTimerID, bool abPause = true) native protected selfonly`

Pause or resume the given timer with `aiTimerID`

it will attempt to pause if `abPause` is true or resume if false

If the timer is already in the requested state nothing happens.

### Function: PauseTimerGameTime
`Function PauseTimerGameTime(int aiTimerID, bool abPause = true) native protected selfonly`

Pause or resume the given game-time timer with aiTimerID

It will attempt to pause if abPause is true or resume if false

If the timer is already in the requested state nothing happens.

### Function: IsBoundGameObjectAvailable
`bool Function IsBoundGameObjectAvailable() native`

Returns true if this object is attached to an in-game object and that object is available to be operated on. If this returns false then any form, alias, or active magic effect native functions will most likely fail.

### Function: RegisterForActorValueChangedEvent
`Function RegisterForActorValueChangedEvent(ObjectReference akObjRef, ActorValue akActorValue) native protected selfonly`

Registers to receive an event when an actor value changed for a specified actor and actor value

### Function: RegisterForActorValueGreaterThanEvent
`Function RegisterForActorValueGreaterThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly`

Registers to receive an event when an actor value is changed for a specified actor and actor value to a value that is greater than the given value

This must be re-registered for every time it is received if the script wants to keep receiving the event

### Function: RegisterForActorValueLessThanEvent
`Function RegisterForActorValueLessThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly`

Registers to receive an event when an actor value is changed for a specified actor and actor value to a value that is less than the given value

This must be re-registered for every time it is received if the script wants to keep receiving the event

### Function: RegisterForAffinityEvent
`Function RegisterForAffinityEvent(AffinityEvent akAffinityEvent) native protected selfonly`

Register for the specified affinity event is fired

### Function: RegisterForAnimationEvent
`bool Function RegisterForAnimationEvent(ObjectReference akSender, string asEventName) native protected selfonly`

Register for the specified animation event from the specified object - returns true if it successfully registered

### Function: RegisterForChallengeEvents
`Function RegisterForChallengeEvents() native protected selfonly`

Register for challenge events

### Function: RegisterForCustomEvent
`Function RegisterForCustomEvent(ScriptObject akSender, CustomEventName asEventName) native protected selfonly`

Register for a custom event to be sent from the specified sender. The event will be sent to:

`Event <type>.<event>(<type> akSender, Var[] akParams)`

For example, `MySpecialEvent` on `MyQuest` would be:

`Event MyQuest.MySpecialEvent(MyQuest akSender, Var[] akParams)`

### Function: RegisterForDetectionLOSGain
`Function RegisterForDetectionLOSGain(Actor akViewer, ObjectReference akTarget) native protected selfonly`

Register for only the first detection-based LOS gain event between the viewer and the target

If the viewer is already looking at the target, an event will be received almost immediately

If the viewer is not the player, the target must be another actor

### Function: RegisterForDetectionLOSLost
`Function RegisterForDetectionLOSLost(Actor akViewer, ObjectReference akTarget) native protected selfonly`

Register for only the first detection-based LOS lost event between the viewer and the target

If the viewer is already not looking at the target, an event will be received almost immediately

If the viewer is not the player, the target must be another actor

### Function: RegisterForDirectLOSGain
`Function RegisterForDirectLOSGain(ObjectReference akViewer, ObjectReference akTarget, string asViewerNode = "", string asTargetNode = "") native protected selfonly`

Register for only the first direct LOS gain event between the viewer and the target

If the viewer is already looking at the target, an event will be received almost immediately

### Function: RegisterForDirectLOSLost
`Function RegisterForDirectLOSLost(ObjectReference akViewer, ObjectReference akTarget, string asViewerNode = "", string asTargetNode = "") native protected selfonly`

Register for only the first direct LOS lost event between the viewer and the target

If the viewer is already not looking at the target, an event will be received almost immediately

### Function: RegisterForDistanceLessThanEvent
`Function RegisterForDistanceLessThanEvent(ScriptObject akObj1, ScriptObject akObj2, float afDistance, int aiEventID = 0) native protected selfonly`

Register for OnDistanceLessThan when the two objects are less than then afDistance apart. The two objects are interchangeable, and if you register for the two swapped it will simply update the distance. The objects may be reference or reference aliases. use a unique aiEventID to specify multiple events per object. Using the same id for multiple register commands will simply update the distance on the existing event

### Function: RegisterForDistanceGreaterThanEvent
`Function RegisterForDistanceGreaterThanEvent(ScriptObject akObj1, ScriptObject akObj2, float afDistance, int aiEventID = 0) native protected selfonly`

Register for OnDistanceGreaterThan when the two objects are greater than then afDistance apart. The two objects are interchangeable, and if you register for the two swapped it will simply update the distance. The objects may be reference or reference aliases. use a unique aiEventID to specify multiple events per object. Using the same id for multiple register commands will simply update the distance  on the existing event

### Function: RegisterForHitEvent
`Function RegisterForHitEvent(ScriptObject akTarget, ScriptObject akAggressorFilter = None, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) native protected selfonly`

Registers for a single hit event. Filters may be exact forms, base objects of references, keywords, factions, reference aliases, ref collection aliases, or form lists containing any or all of them. This also filters any remote hit events that come in.

The power/sneak/bash/block filters are -1 for no filter, 0 (or false) for false only, and 1 (or true) for true only.

Targets can be references, ref aliases, or ref collection aliases

If abMatch is false, then it matches anything that DOESN'T match the filter (NOTs the whole thing).

Objects without registrations CANNOT receive hit events!

### Function: RegisterForHitEventAggressorRefArray
`Function RegisterForHitEventAggressorRefArray(ScriptObject akTarget, ObjectReference[] akAggressorFilterRefArray, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) protected selfonly`

takes an array for aggressors and calls `RegisterForHitEvent` for each one as `akAgressorFilter`

### Function: RegisterForHitEventAggressorFactionArray
`Function RegisterForHitEventAggressorRefAliasArray(ScriptObject akTarget, ReferenceAlias[] akAggressorFilterRefAliasArray, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) protected selfonly`

takes an array for aggressors and calls `RegisterForHitEvent` for each one as `akAgressorFilter`

### Function: RegisterForMagicEffectApplyEvent
`Function RegisterForMagicEffectApplyEvent(ScriptObject akTarget, ScriptObject akCasterFilter = None, Form akEffectFilter = None, bool abMatch = true) native protected selfonly`

Registers for a single magic effect apply event. Filters may be exact forms, base objects of references, keywords, factions, reference aliases, ref collection aliases, or form lists containing any or all of them. This also filters any remote magic effect apply events that come in.

Targets can be references, ref aliases, or ref collection aliases

If abMatch is false, then it matches anything that DOESN'T match the filter (NOTs the whole thing).

Objects without registrations CANNOT receive magic effect apply events!

### Function: RegisterForMenuOpenCloseEvent
`Function RegisterForMenuOpenCloseEvent(string asMenuName) native protected selfonly`

Registers this alias to receive events when menus are opened / closed

### Function: RegisterForPlayerSleep
`Function RegisterForPlayerSleep() native protected selfonly`

Registers this form to receive events when the player sleeps and wakes up

### Function: RegisterForPlayerTeleport
`Function RegisterForPlayerTeleport() native protected selfonly`

Registers this form to receive events when the player teleports (load door, fast travel, moveto)

### Function: RegisterForPlayerWait
`Function RegisterForPlayerWait() native protected selfonly`

Registers this form to receive events when the player waits

### Function: RegisterForRadiationDamageEvent
`Function RegisterForRadiationDamageEvent(ScriptObject akTarget) native protected selfonly`

Registers for a single radiation damage event from the specified target.

Targets can be actors, ref aliases, or ref collection aliases

Objects without registrations CANNOT receive radiation damage events!

### Function: RegisterForRemoteEvent
`bool Function RegisterForRemoteEvent(ScriptObject akEventSource, ScriptEventName asEventName) native protected selfonly`

Register for the specified event from the specified source. Event must be one sent by the game itself, and not an event defined in ScriptObject. The event will be sent to:

`Event <type>.<event>(<type> akSender, <event args>)`

For example, OnDeath on an Actor would be:

`Event Actor.OnDeath(Actor akSender, Actor akKiller)`

But OnDeath on a reference alias would be:

`Event ReferenceAlias.OnDeath(ReferenceAlias akSender, Actor akKiller)`

Returns true if the registration succeeded

### Function: RegisterForTrackedStatsEvent
`Function RegisterForTrackedStatsEvent(string asStat, int aiThreshold) native protected selfonly`

Registers this script to receive a single-shot stat event when the stat meets or passes the threshold

If the stat already meets or passes the threshold the event will be sent immediately

### Function: RegisterForStarmapTargetSelectEvent
`Function RegisterForStarmapTargetSelectEvent() native protected selfonly`

Registers to receive events from Starmap menu

### Function: RegisterForPlanetSiteSelectEvent
`Function RegisterForPlanetSiteSelectEvent() native protected selfonly`

Registers to receive events from PlanetLandingSiteSelectMenu

### Function: RegisterForTutorialEvent
`Function RegisterForTutorialEvent(String asEventName) native protected selfonly`

Registers to receive tutorial-related events

### Function: RegisterForGameplayOptionChangedEvent
`Function RegisterForGameplayOptionChangedEvent() native protected selfonly`

Registers to receive GameplayOptionChanged events from the settings menu

### Function: RemoveAllInventoryEventFilters
`Function RemoveAllInventoryEventFilters() native protected selfonly`

Remove all inventory event filters from this effect - it will no longer receive any inventory add/remove events

### Function: RemoveInventoryEventFilter
`Function RemoveInventoryEventFilter(Form akFilter) native protected selfonly`

Remove an inventory event filter from this object. Item added/removed events matching the specified form (or in the specified form list) will no longer be let through.

Objects without filters CANNOT receive inventory add/remove events!

### Function: SendCustomEvent
`Function SendCustomEvent(CustomEventName asEvent, Var[] akArgs = None) native protected selfonly`

Sends out a custom event from this object. The custom event must be defined using "`CustomEvent <name of event>`" somewhere in the script that sends it or its parents

### Function: SetPropertyValue
`Function SetPropertyValue(string asPropertyName, Var aValue) native`

Sets a property value on this script specified by name. Note that the compiler cannot check that the property exists, nor that the value is the right type. It will also not be able to auto-cast, so you must pre-cast the value to the right type (derived or parent types won't work). Will error if the property is not valid, doesn't exist on the object, is read-only or an auto-property specified as const.

### Function: SetPropertyValueNoWait
`Function SetPropertyValueNoWait(string asPropertyName, Var aValue) native`

Sets a property value on this script without waiting for it to return. Note that the compiler cannot check that the property exists, nor that the value is the right type. It will also not be able to auto-cast, so you must pre-cast the value to the right type (derived or parent types won't work). Will error if the property is not valid, doesn't exist on the object, is read-only or an auto-property specified as const.

### Function: StartTimer
`Function StartTimer(float afInterval, int aiTimerID = 0) native protected selfonly`

Start a timer on this script with the specified ID. Interval is in seconds and the timer event will fire only once.

### Function: StartTimerGameTime
`Function StartTimerGameTime(float afInterval, int aiTimerID = 0) native protected selfonly`

Start a game-time timer on this script with the specified ID. Interval is in hours and the timer event will fire only once.

### Function: UnregisterForActorValueChangedEvent
`Function UnregisterForActorValueChangedEvent(ObjectReference akObjRef, ActorValue akActorValue) native protected selfonly`

Unregister for the actor value changed event for the specified actor and actor value.

### Function: UnregisterForActorValueGreaterThanEvent
`Function UnregisterForActorValueGreaterThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly`

Unregister for the actor value greater than event for the specified actor, actor value and comparison value.

### Function: UnregisterForActorValueLessThanEvent
`Function UnregisterForActorValueLessThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly`

Unregister for the actor value greater than event for the specified actor, actor value and comparison value.

### Function: UnregisterForAffinityEvent
`Function UnregisterForAffinityEvent(AffinityEvent akAffinityEvent) native protected selfonly`

Unregister for an affinity event

### Function: UnregisterForAllActorValueEvents
`Function UnregisterForAllActorValueEvents() native protected selfonly`

Unregister for all actor value events

### Function: UnregisterForAllAffinityEvents
`Function UnregisterForAllAffinityEvents() native protected selfonly`

Unregister for all affinity events

### Function: UnregisterForAllEvents
`Function UnregisterForAllEvents() native protected selfonly`

Remove all event registrations - useful if you're trying to delete something and event registrations are keeping it around

### Function: UnregisterForAllCustomEvents
`Function UnregisterForAllCustomEvents() native protected selfonly`

Remove all custom event registrations

### Function: UnregisterForAllHitEvents
`Function UnregisterForAllHitEvents(ScriptObject akTarget = None) native protected selfonly`

Remove all hit event registrations - if target is `None` - ALL event registrations for this script are removed

### Function: UnregisterForAllMagicEffectApplyEvents
`Function UnregisterForAllMagicEffectApplyEvents(ScriptObject akTarget = None) native protected selfonly`

Remove all magic effect apply registrations - if target is `None` - ALL event registrations for this script are removed

### Function: UnregisterForAllMenuOpenCloseEvents
`Function UnregisterForAllMenuOpenCloseEvents() native protected selfonly`

Remove all menu open/close event registrations

### Function: UnregisterForAllRadiationDamageEvents
`Function UnregisterForAllRadiationDamageEvents() native protected selfonly`

Remove all radiation damage event registrations

### Function: UnregisterForAllRemoteEvents
`Function UnregisterForAllRemoteEvents() native protected selfonly`

Remove all remote event registrations

### Function: UnregisterForAllTrackedStatsEvents
`Function UnregisterForAllTrackedStatsEvents() native protected selfonly`

Remove all tracked stat event registrations

### Function: UnregisterForAnimationEvent
`Function UnregisterForAnimationEvent(ObjectReference akSender, string asEventName) native protected selfonly`

Unregister for the specified animation event from the specified object

### Function: UnregisterForChallengeEvents
`Function UnregisterForChallengeEvents() native protected selfonly`

Unregisters this form to receive events when challenges are completed

### Function: UnregisterForCustomEvent
`Function UnregisterForCustomEvent(ScriptObject akSender, CustomEventName asEventName) native protected selfonly`

Unregister for the specified custom event from the specified object

### Function: UnregisterForDistanceEvents
`Function UnregisterForDistanceEvents(ScriptObject akObj1, ScriptObject akObj2, int aiEventID = -1) native protected selfonly`

Unregister for any distance events between the two objects (which are interchangable)

specify event id to unregister for a specific event, -1 to unregister for all events matching the two objects

### Function: UnregisterForHitEvent
`Function UnregisterForHitEvent(ScriptObject akTarget, ScriptObject akAggressorFilter = None, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) native protected selfonly`

Unregister for the specified hit event.

### Function: UnregisterForLOS
`Function UnregisterForLOS(ObjectReference akViewer, ObjectReference akTarget) native protected selfonly`

Unregister for any LOS events between the viewer and target

### Function: UnregisterForMagicEffectApplyEvent
`Function UnregisterForMagicEffectApplyEvent(ScriptObject akTarget, ScriptObject akCasterFilter = None, Form akEffectFilter = None, bool abMatch = true) native protected selfonly`

Unregister for the specified magic effect apply event.

### Function: UnregisterForMenuOpenCloseEvent
`Function UnregisterForMenuOpenCloseEvent(string asMenuName) native protected selfonly`

Unregister for the specified menu open/close event

### Function: UnregisterForPlayerSleep
`Function UnregisterForPlayerSleep() native protected selfonly`

Unregisters this form to receive events when the player sleeps and wakes up

### Function: UnregisterForPlayerTeleport
`Function UnregisterForPlayerTeleport() native protected selfonly`

Unregisters this form to receive events when the player teleports

### Function: UnregisterForPlayerWait
`Function UnregisterForPlayerWait() native protected selfonly`

Unregisters this form to receive events when the player waits

### Function: UnregisterForRadiationDamageEvent
`Function UnregisterForRadiationDamageEvent(ScriptObject akTarget) native protected selfonly`

Unregister for the specified radiation damage event

### Function: UnregisterForRemoteEvent
`Function UnregisterForRemoteEvent(ScriptObject akEventSource, ScriptEventName asEventName) native protected selfonly`

Unregister this script for the specified event from the specified sender

### Function: UnregisterForTrackedStatsEvent
`Function UnregisterForTrackedStatsEvent(string asStat) native protected selfonly`

Unregisters this script from receiving an event for the specified stat

### Function: UnregisterForTrackedStatsEventThreshold
`Function UnregisterForTrackedStatsEventThreshold(string asStat, int aiThreshold) native protected selfonly`

Unregisters this script from receiving an event for the specified stat at the specified threshold

### Function: UnregisterForStarmapTargetSelectEvent
`Function UnregisterForStarmapTargetSelectEvent() native protected selfonly`

Unregisters from receiving events from Starmap menu

### Function: UnregisterForPlanetSiteSelectEvent
`Function UnregisterForPlanetSiteSelectEvent() native protected selfonly`

Unregisters from receiving events from PlanetLandingSiteSelectMenu

### Function: UnregisterForTutorialEvent
`Function UnregisterForTutorialEvent( String asEventName ) native protected selfonly`

Unregisters from receiving tutorial-related events

### Function: UnregisterForGameplayOptionChangedEvent
`Function UnregisterForGameplayOptionChangedEvent() native protected selfonly`

Unregisters from receiving GameplayOptionChanged events from the settings menu

### Script: ActiveMagicEffect
`Scriptname ActiveMagicEffect extends ScriptObject Native Hidden`

#### Event: OnEffectStart
`Event OnEffectStart(ObjectReference akTarget, Actor akCaster, MagicEffect akBaseEffect, float afMagnitude, float afDuration)`

Event received when this effect is first started (OnInit may not have been run yet!)

#### Event: OnEffectFinish
`Event OnEffectFinish(ObjectReference akTarget, Actor akCaster, MagicEffect akBaseEffect, float afMagnitude, float afDuration)`

Event received when this effect is finished (effect may already be deleted, calling functions on this effect will fail)

#### Event: OnActivate
`Event OnActivate(ObjectReference akActionRef)`

Event received when this reference is activated

Received from the actor this effect is attached to

Event from object reference

#### Event: OnBuilderMenuSelect
`Event OnBuilderMenuSelect(ActorValue akActorValue)`

Event received when the produced resource on an Workshop producer/builder has changed.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnCellAttach
`Event OnCellAttach()`

Event received when this object's parent cell is attached

Received from the actor this effect is attached to

Event from object reference

#### Event: OnCellDetach
`Event OnCellDetach()`

Event received when this object's parent cell is detached

Received from the actor this effect is attached to

Event from object reference

#### Event: OnCellLoad
`Event OnCellLoad()`

Event received when every object in this object's parent cell is loaded (TODO: Find restrictions)

Received from the actor this effect is attached to

Event from object reference

#### Event: OnClose
`Event OnClose(ObjectReference akActionRef)`

Event received when this object is closed

Received from the actor this effect is attached to

Event from object reference

#### Event: OnContainerChanged
`Event OnContainerChanged(ObjectReference akNewContainer, ObjectReference akOldContainer)`

Event received when this object enters, exits, or changes containers

Received from the actor this effect is attached to

Event from object reference

#### Event: OnCrewAssigned
`Event OnCrewAssigned(Actor akCrew, ObjectReference akAssignmentRef, ObjectReference akPreviousAssignmentRef)`

Event received when a reference has a crew member assigned.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnCrewDismissed
`Event OnCrewDismissed(Actor akCrew, ObjectReference akPreviousAssignmentRef)`

Event received when a reference has a crew member dismissed.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnDestroyed
`Event OnDestroyed(ObjectReference akDestroyer)`

Event received when this reference is destroyed

Received from the actor this effect is attached to

Event from object reference

#### Event: OnDestructionStageChanged
`Event OnDestructionStageChanged(int aiOldStage, int aiCurrentStage)`

Event received when this reference's destruction stage has changed

Received from the actor this effect is attached to

Event from object reference

#### Event: OnEnterFurniture
`Event OnEnterFurniture(Actor akActionRef)`

Event received when this furniture is entered.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnEquipped
`Event OnEquipped(Actor akActor)`

Event received when this object is equipped by an actor

Received from the actor this effect is attached to

Event from object reference

#### Event: OnExitFurniture
`Event OnExitFurniture(ObjectReference akActionRef)`

Event received when this furniture is exited.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnGrab
`Event OnGrab()`

Event received when this object is grabbed by the player

Received from the actor this effect is attached to

Event from object reference

#### Event: OnItemAdded
`Event OnItemAdded(Form akBaseItem, int aiItemCount, ObjectReference akItemReference, ObjectReference akSourceContainer, int aiTransferReason)`

Event received when an item is added to this object's inventory. If the item is a persistent reference, `akItemReference` will point at it - otherwise the parameter will be `None`. For valid Transfer Reasons please refer to the wiki.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnItemRemoved
`Event OnItemRemoved(Form akBaseItem, int aiItemCount, ObjectReference akItemReference, ObjectReference akDestContainer, int aiTransferReason)`

Event received when an item is removed from this object's inventory. If the item is a persistent reference, `akItemReference` will point at it - otherwise the parameter will be `None`. For valid Transfer Reasons please refer to the wiki.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnLoad
`Event OnLoad()`

Event received when this object is completely loaded - will be fired every time this object is loaded

Received from the actor this effect is attached to

Event from object reference

#### Event: OnLockStateChanged
`Event OnLockStateChanged()`

Event received when the lock on this object changes

Received from the actor this effect is attached to

Event from object reference

#### Event: OnMapMarkerDiscovered
`Event OnMapMarkerDiscovered()`

Received when this map marker is discovered

Received from the actor this effect is attached to

Event from object reference

#### Event: OnObjectRepaired
`Event OnObjectRepaired(ObjectReference akReference)`

Event received when an item has been repaired

Received from the actor this effect is attached to

Event from object reference

#### Event: OnObjectDestroyed
`Event OnObjectDestroyed(ObjectReference akReference)`

Event received when an item has been destroyed

Received from the actor this effect is attached to

Event from object reference

#### Event: OnOpen
`Event OnOpen(ObjectReference akActionRef)`

Event received when this object is opened

Received from the actor this effect is attached to

Event from object reference

#### Event: OnOutpostItemPowerOff
`Event OnOutpostItemPowerOff(ObjectReference akPoweredItem)`

Event received when an Outpost item loses power

Received from the actor this effect is attached to

Event from object reference

#### Event: OnOutpostItemPowerOn
`Event OnOutpostItemPowerOn(ObjectReference akPoweredItem, ObjectReference akPowerGenerator)`

Event received when an Outpost item receives power

Received from the actor this effect is attached to

Event from object reference

#### Event: OnPipboyRadioDetection
`Event OnPipboyRadioDetection( bool abDetected )`

Event that occurs when the Pipboy enters/leaves the outer-radius of this radio ref

Received from the actor this effect is attached to

Event from object reference

#### Event: OnPlayerDialogueTarget
`Event OnPlayerDialogueTarget()`

Event received when ref goes into dialogue with player

Received from the actor this effect is attached to

Event from object reference

#### Event: OnPowerOn
`Event OnPowerOn(ObjectReference akPowerGenerator)`

Event received when a workshop item receives power

Received from the actor this effect is attached to

Event from object reference

#### Event: OnPowerOff
`Event OnPowerOff()`

Event received when a workshop loses all power

Received from the actor this effect is attached to

Event from object reference

#### Event: OnQuickContainerOpened
`Event OnQuickContainerOpened()`

Received if the quick container opens

Received from the actor this effect is attached to

Event from object reference

#### Event: OnRead
`Event OnRead()`

Event received when this object, if a book, is read

Received from the actor this effect is attached to

Event from object reference

#### Event: OnRelease
`Event OnRelease()`

Event received when this object is released by the player

Received from the actor this effect is attached to

Event from object reference

#### Event: OnReset
`Event OnReset()`

Event received when this reference is reset

Received from the actor this effect is attached to

Event from object reference

#### Event: OnScanned
`Event OnScanned()`

Received when this object is scanned

Received from the actor this effect is attached to

Event from object reference

#### Event: OnSell
`Event OnSell(Actor akSeller)`

Event received when this reference is sold by an actor

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTerminalMenuItemRun
`Event OnTerminalMenuItemRun(int auiMenuItemID, TerminalMenu akTerminalBase, ObjectReference akTerminalRef)`

Received if terminal object has menu item clicked

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopCargoLinkChanged
`Event OnWorkshopCargoLinkChanged(ObjectReference akOldTarget, ObjectReference akNewTarget)`

Event that is triggered when the target for a cargo link on workshop item changes.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnSpellCast
`Event OnSpellCast(Form akSpell)`

Event received when a spell is cast by this object

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTranslationAlmostComplete
`Event OnTranslationAlmostComplete()`

Event received when translation is almost complete (from a call to TranslateTo, "almost" is determined by a gamesetting, default is 90% of the way)

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTranslationComplete
`Event OnTranslationComplete()`

Event received when translation is complete (from a call to TranslateTo)

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTranslationFailed
`Event OnTranslationFailed()`

Event received when translation is aborted (from a call to StopTranslateTo)

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTrapHitStart
`Event OnTrapHitStart(ObjectReference akTarget, float afXVel, float afYVel, float afZVel, float afXPos, float afYPos, float afZPos, int aeMaterial, bool abInitialHit, int aeMotionType)`

Event receeved when this starts hitting a target

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTrapHitStop
`Event OnTrapHitStop(ObjectReference akTarget)`

Event received when this stops hitting a target

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTriggerEnter
`Event OnTriggerEnter(ObjectReference akActionRef)`

Event received when this trigger volume is entered

Received from the actor this effect is attached to

Event from object reference

#### Event: OnTriggerLeave
`Event OnTriggerLeave(ObjectReference akActionRef)`

Event received when this trigger volume is left

Received from the actor this effect is attached to

Event from object reference

#### Event: OnUnequipped
`Event OnUnequipped(Actor akActor)`

Event received when this object is unequipped by an actor

Received from the actor this effect is attached to

Event from object reference

#### Event: OnUnload
`Event OnUnload()`

Event received when this object is being unloaded - will be fired every time this object is unloaded

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopFlyCam
`Event OnWorkshopFlyCam(bool aStart)`

Event received when the player enters or leaves Workshop FlyCam

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopMode
`Event OnWorkshopMode(bool aStart)`

Event received when the player enters or leaves Workshop Mode

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopObjectGrabbed
`Event OnWorkshopObjectGrabbed(ObjectReference akReference)`

Event received when the player grabs an existing object reference for edit while in Workshop mode.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopObjectMoved
`Event OnWorkshopObjectMoved(ObjectReference akReference)`

Event received when an existing workshop item is moved in the world

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopObjectPlaced
`Event OnWorkshopObjectPlaced(ObjectReference akReference)`

Event received when a workshop item is placed in the world

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopObjectRemoved
`Event OnWorkshopObjectRemoved(ObjectReference akReference)`

Event received when a workshop item is removed ( from world and added back to workshop )

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopOutputLink
`Event OnWorkshopOutputLink(ObjectReference akSource, ObjectReference akTarget)`

Event received when a new Output Link is created at a Workshop.

Received from the actor this effect is attached to

Event from object reference

#### Event: OnWorkshopNPCTransfer
`Event OnWorkshopNPCTransfer(Location akNewWorkshop, Keyword akActionKW)`

Event that occurs when a workshop NPC is directed to move to another settlement

Received from the actor this effect is attached to

Event from object reference

#### Event: OnActorActivatedRef
`Event OnActorActivatedRef(ObjectReference akActivatedRef)`

Event received when this actor activates a ref

Received from the actor this effect is attached to

Event from actor

#### Event: OnAffinityEvent
`Event OnAffinityEvent(AffinityEvent akAffinityEvent, ActorValue akActorValue, GlobalVariable akReactionValue, ObjectReference akTarget)`

Event received when affinity event is run

Received from the actor this effect is attached to

Event from actor

#### Event: OnCombatListAdded
`Event OnCombatListAdded(Actor akTarget)`

Event that is triggered when this actor adds another actor to its combat list.

Received from the actor this effect is attached to

Event from actor

#### Event: OnCombatListRemoved
`Event OnCombatListRemoved(Actor akTarget)`

Event that is triggered when this actor removes another actor from its combat list.

Received from the actor this effect is attached to

Event from actor

#### Event: OnCombatStateChanged
`Event OnCombatStateChanged(ObjectReference akTarget, int aeCombatState)`

Event that is triggered when this actor's combat state against the target changes

State is as follows:

0 - not in combat

1 - in combat

2 - searching

Received from the actor this effect is attached to

Event from actor

#### Event: OnCommandModeCompleteCommand
`Event OnCommandModeCompleteCommand(int aeCommandType, ObjectReference akTarget)`

Event received when the actor completes a command in command mode.

Type is as follows:

0 - None

1 - Call

2 - Follow

3 - Move

4 - Attack

5 - Inspect

6 - Retrieve

7 - Stay

8 - Release

9 - Heal

10 - Assign

11 - Ride

12 - Enter

Received from the actor this effect is attached to

Event from actor

#### Event: OnCommandModeEnter
`Event OnCommandModeEnter()`

Event received when the player begins commanding this actor.

Received from the actor this effect is attached to

Event from actor

#### Event: OnCommandModeExit
`Event OnCommandModeExit()`

Event received when the player ends commanding this actor.

Received from the actor this effect is attached to

Event from actor

#### Event: OnCommandModeGiveCommand
`Event OnCommandModeGiveCommand(int aeCommandType, ObjectReference akTarget)`

Event received when the player gives actor a command in command mode.

Type is as follows:

0 - None

1 - Call

2 - Follow

3 - Move

4 - Attack

5 - Inspect

6 - Retrieve

7 - Stay

8 - Release

9 - Heal

10 - Assign

11 - Ride

12 - Enter

Received from the actor this effect is attached to

Event from actor

#### Event: OnCompanionDismiss
`Event OnCompanionDismiss()`

Received when player dismisses teammate companion

Received from the actor this effect is attached to

Event from actor

#### Event: OnConsciousnessStateChanged
`Event OnConsciousnessStateChanged(bool abUnconscious)`

Event that is triggered when this actor's consciousness state changes

Received from the actor this effect is attached to

Event from actor

#### Event: OnCripple
`Event OnCripple(ActorValue akActorValue, bool abCrippled)`

Received immediately after a limb has become crippled or uncrippled.

Received from the actor this effect is attached to

Event from actor

#### Event: OnDeferredKill
`Event OnDeferredKill(Actor akKiller)`

Event that is triggered when this actor gets a deferred kill added (they were in deferred kill mode and got "killed")

Received from the actor this effect is attached to

Event from actor

#### Event: OnDeath
`Event OnDeath(ObjectReference akKiller)`

Event that is triggered when this actor finishes dying

Received from the actor this effect is attached to

Event from actor

#### Event: OnDifficultyChanged
`Event OnDifficultyChanged(int aOldDifficulty, int aNewDifficulty)`

Event received when the player changes their difficulty

Type is as follows:

0 - Very Easy

1 - Easy

2 - Normal

3 - Hard

4 - Very Hard

5 - Survival

Received from the actor this effect is attached to

Event from actor

#### Event: OnDying
`Event OnDying(ObjectReference akKiller)`

Event that is triggered when this actor begins dying

Received from the actor this effect is attached to

Event from actor

#### Event: OnEnterBleedout
`Event OnEnterBleedout()`

Event received when an actor enters bleedout.

Received from the actor this effect is attached to

Event from actor

#### Event: OnEnterOutpostBeaconMode
`Event OnEnterOutpostBeaconMode()`

Event received when the player enters Outpost Beacon placeement mode.

Received from the actor this effect is attached to

Event from actor

#### Event: OnEnterShipInterior
`Event OnEnterShipInterior(ObjectReference akShip)`

Event received when an actor enters a ship interior cell

Received from the actor this effect is attached to

Event from actor

#### Event: OnEnterSneaking
`Event OnEnterSneaking()`

Event received when an actor enters sneaking.

Received from the actor this effect is attached to

Event from actor

#### Event: OnEscortWaitStart
`Event OnEscortWaitStart()`

Event received when this actor is in an Escort procedure and begins waiting for the escorted actor to catch up.

Received from the actor this effect is attached to

Event from actor

#### Event: OnEscortWaitStop
`Event OnEscortWaitStop()`

Event received when this actor is in an Escort procedure and stops waiting because the escorted actor has caught up.

Received from the actor this effect is attached to

Event from actor

#### Event: OnExitShipInterior
`Event OnExitShipInterior(ObjectReference akShip)`

Event received when an actor exits a ship interior cell

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerFollowerWarp
`Event OnPlayerFollowerWarp(ObjectReference akFollower)`

Event received when a player follower is warped

Received from the actor this effect is attached to

Event from actor

#### Event: OnGetUp
`Event OnGetUp(ObjectReference akFurniture)`

Event that is triggered when this actor leaves the furniture

Received from the actor this effect is attached to

Event from actor

#### Event: OnHomeShipSet
`Event OnHomeShipSet(SpaceshipReference akShip, SpaceshipReference akPrevious)`

Event that is triggered when the actors home ship is set.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerFailedPlotRoute
`Event OnPlayerFailedPlotRoute(int aeFailedPlotReason)`

Event received when the player plots a failed starmap route

Type is as follows:

0 - Success

1 - Insufficient Fuel

2 - Out of Range

3 - Unexplored System

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerModifiedShip
`Event OnPlayerModifiedShip(SpaceshipReference akShip)`

Event that is triggered when an actor modifies a ship

Received from the actor this effect is attached to

Event from actor

#### Event: OnItemEquipped
`Event OnItemEquipped(Form akBaseObject, ObjectReference akReference)`

Event received when this actor equips something - akReference may be None if object is not persistent

Received from the actor this effect is attached to

Event from actor

#### Event: OnItemUnequipped
`Event OnItemUnequipped(Form akBaseObject, ObjectReference akReference)`

Event received when this actor unequips something - akReference may be None if object is not persistent

Received from the actor this effect is attached to

Event from actor

#### Event: OnKill
`Event OnKill(ObjectReference akVictim)`

Event that is triggered when this actor kills another

Received from the actor this effect is attached to

Event from actor

#### Event: OnLocationChange
`Event OnLocationChange(Location akOldLoc, Location akNewLoc)`

Event that is triggered when this actor changes from one location to another

Received from the actor this effect is attached to

Event from actor

#### Event: OnPackageChange
`Event OnPackageChange(Package akOldPackage)`

Event received when this actor's package changes

Received from the actor this effect is attached to

Event from actor

#### Event: OnPackageEnd
`Event OnPackageEnd(Package akOldPackage)`

Event received when this actor's package ends

Received from the actor this effect is attached to

Event from actor

#### Event: OnPackageStart
`Event OnPackageStart(Package akNewPackage)`

Event received when this actor starts a new package

Received from the actor this effect is attached to

Event from actor

#### Event: OnPartialCripple
`Event OnPartialCripple(ActorValue akActorValue, bool abCrippled)`

Received immediately after the limb of a robot (or other actor whose race allows sub-segment damage) has become (or ceased to be) partially crippled.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPickLock
`Event OnPickLock(ObjectReference akLockedRef, bool abCrime, bool abSucceeded, TerminalMenu akLockedTerminalMenu, int aiTerminalMenuItem)`

Event received when an actor picks a lock

Received from the actor this effect is attached to

Event from actor

#### Event: OnPickpocketFailed
`Event OnPickpocketFailed()`

Received when the player fails to pickpocket this actor

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerCompleteResearch
`Event OnPlayerCompleteResearch(ObjectReference akBench, Location akLocation, ResearchProject akProject)`

Received when player completes research

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerCraftItem
`Event OnPlayerCraftItem(ObjectReference akBench, Location akLocation, Form akCreatedItem)`

Received when player crafts an item

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerCreateRobot
`Event OnPlayerCreateRobot(Actor akNewRobot)`

Received when player creates a new robot

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerEnterVertibird
`Event OnPlayerEnterVertibird(ObjectReference akVertibird)`

Received when player enters vertibird

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerFallLongDistance
`Event OnPlayerFallLongDistance(float afDamage)`

Received when player takes fall damage

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerFireWeapon
`Event OnPlayerFireWeapon(Form akBaseObject)`

Received when player fires a weapon out of combat and based on timer

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerHealTeammate
`Event OnPlayerHealTeammate(Actor akTeammate)`

Received when player heals his teammate

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerItemAdded
`Event OnPlayerItemAdded(Form akBaseObject, ObjectReference akOwner, ObjectReference akSourceContainer, int aeAcquireType)`

Received when the player gains an item in their inventory

aeAcquireType is one of the following:

0: None

1: Steal

2: Buy

3: Pickpocket

4: Pickup

5: Container

6: Dead body

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerLoadGame
`Event OnPlayerLoadGame()`

Received immediately after the player has loaded a save game. A good time to check for additional content.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerLoiteringBegin
`Event OnPlayerLoiteringBegin()`

Received when player starts loitering

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerLoiteringEnd
`Event OnPlayerLoiteringEnd()`

Received when player stops loitering

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerModArmorWeapon
`Event OnPlayerModArmorWeapon(Form akBaseObject, ObjectMod akModBaseObject)`

Received when player mods a weapon or armor in the menu.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerModRobot
`Event OnPlayerModRobot(Actor akRobot, ObjectMod akModBaseObject)`

Received when the player mods a robot

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerSwimming
`Event OnPlayerSwimming()`

Received when player starts swimming

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerUseWorkBench
`Event OnPlayerUseWorkBench(ObjectReference akWorkBench)`

Received when player uses a workbench

Received from the actor this effect is attached to

Event from actor

#### Event: OnRaceSwitchComplete
`Event OnRaceSwitchComplete()`

Event received when this actor finishes changing its race

Received from the actor this effect is attached to

Event from actor

#### Event: OnRecoverFromBleedout
`Event OnRecoverFromBleedout()`

Event received when an actor exits bleedout.

Received from the actor this effect is attached to

Event from actor

#### Event: OnSit
`Event OnSit(ObjectReference akFurniture)`

Event that is triggered when this actor sits in the furniture

Received from the actor this effect is attached to

Event from actor

#### Event: OnSpeechChallengeAvailable
`Event OnSpeechChallengeAvailable(ObjectReference akSpeaker)`

Received when player gets a speech challenge in dialogue

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerPlanetSurveyComplete
`Event OnPlayerPlanetSurveyComplete(Planet akPlanet)`

Received when player completely surveyed a planet

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerScannedObject
`Event OnPlayerScannedObject(ObjectReference akScannedRef)`

Received by the player when they scan an object

Received from the actor this effect is attached to

Event from actor

#### Event: OnOutpostPlaced
`Event OnOutpostPlaced(ObjectReference akOutpostBeacon)`

Received when player placed an outpost beacon

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerArrested
`Event OnPlayerArrested(ObjectReference akGuard, Location akLocation, int aeCrimeType )`

Event that is triggered when the player is arrested.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerAssaultActor
`Event OnPlayerAssaultActor(ObjectReference akVictim, Location akLocation, bool aeCrime )`

Event that is triggered when the player assaults someone.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerCrimeGold
`Event OnPlayerCrimeGold(ObjectReference akVictim, Form akFaction, int aeCrimeGold, int aeCrimeType )`

Event that is triggered when the player gets crimegold .

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerJail
`Event OnPlayerJail(ObjectReference akGuard, Form akFaction,  Location akLocation,int aeCrimeGold)`

Event that is triggered when the player goes to jail.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerPayFine
`Event OnPlayerPayFine(ObjectReference akGuard, Form akFaction, int aeCrimeGold)`

Event that is triggered when the player pays fine.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerMurderActor
`Event OnPlayerMurderActor(ObjectReference akVictim, Location akLocation, bool aeCrime )`

Event that is triggered when the player murders someone.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerTrespass
`Event OnPlayerTrespass(ObjectReference akVictim, Location akLocation,bool aeCrime)`

Event that is triggered when the player trespassing.

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerBuyShip
`Event OnPlayerBuyShip(SpaceshipReference akShip)`

Event that is triggered when the player buys a ship

Received from the actor this effect is attached to

Event from actor

#### Event: OnPlayerSellShip
`Event OnPlayerSellShip(SpaceshipReference akShip)`

Event that is triggered when the player sells a ship

Received from the actor this effect is attached to

Event from actor

#### Event: OnShipBought
`Event OnShipBought()`

Event this is triggered when a ship is bought

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipDock
`Event OnShipDock(bool abComplete, SpaceshipReference akDocking, SpaceshipReference akParent)`

Event received when a ship initiates and completes docking with a parent

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipFarTravel
`Event OnShipFarTravel(Location aDepartureLocation, Location aArrivalLocation, int aState)`

Event received when a ship begins or ends far travel - State { Departure = 0, Arrival = 1 }

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipGravJump
`Event OnShipGravJump(Location aDestination, int aState)`

Event received when a ship grav jump event occurs - State { Initiated = 0, AnimStarted = 1, Completed = 2, Failed = 3 }

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipLanding
`Event OnShipLanding(bool abComplete)`

Event received when a ship initiates or completes landing

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipRampDown
`Event OnShipRampDown()`

Event received when a ship's landing ramp has lowereed all the way and connected to the surrounding navmesh

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipRefueled
`Event OnShipRefueled(int aFuelAdded)`

Event that is triggered when fuel has been added to this spaceship

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipScan
`Event OnShipScan(Location aPlanet, ObjectReference[] aMarkersArray)`

Event that is triggered when the player scans a planet with this spaceship

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipSold
`Event OnShipSold()`

Event this is triggered when a ship is sold

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipSystemDamaged
`Event OnShipSystemDamaged(ActorValue akSystem, int aBlocksLost, bool aElectromagneticDamage, bool aFullyDamaged)`

Event that is triggered when one of this spaceship's systems loses a power block due to damage

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipSystemPowerChange
`Event OnShipSystemPowerChange(ActorValue akSystem, bool abAddPower, bool abDamageRelated)`

Event received when a ship system adds or removes power

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipSystemRepaired
`Event OnShipSystemRepaired(ActorValue akSystem, int aBlocksGained, bool aElectromagneticDamage)`

Event that is triggered when one of this spaceship's systems gains a power block due to being repaired

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipTakeOff
`Event OnShipTakeOff(bool abComplete)`

Event received when a ship initiates or completes takeoff

Received from the actor this effect is attached to

Event from ship

#### Event: OnShipUndock
`Event OnShipUndock(bool abComplete, SpaceshipReference akUndocking, SpaceshipReference akParent)`

Event received when a ship initiates or completes undocking with a parent

Received from the actor this effect is attached to

Event from ship

#### Function: Dispel
`Function Dispel() native`

Dispel this effect

#### Function: GetBaseObject
`MagicEffect Function GetBaseObject() native`

Get the base MagicEffect this active effect is using

#### Function: GetCasterActor
`Actor Function GetCasterActor() native`

Get the actor that cast this spell

#### Function: GetDuration
`float Function GetDuration() native`

Get the duration of this effect

#### Function: GetElapsedTime
`float Function GetElapsedTime() native`

Get the elapsed time of this effect

#### Function: GetMagicItem
`Form Function GetMagicItem() native`

Gets the magic item associated with this effect. May be a Potion, Enchantment, Ingredient, or Spell

#### Function: GetMagnitude
`float Function GetMagnitude() native`

Get the magnitude of this effect

#### Function: GetResistanceValue
`ActorValue Function GetResistanceValue() native`

Get the Resistance ActorValue of this effect

#### Function: GetTargetActor
`Actor Function GetTargetActor() native`

Get the actor this spell is targeting (is attached to)

#### Function: StartObjectProfiling
`Function StartObjectProfiling() native debugOnly`

Turns on profiling for this specific object and all scripts attached to it - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

#### Function: StopObjectProfiling
`Function StopObjectProfiling() native debugOnly`

Turns off profiling for this specific object and all scripts attached to it - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Script: Alias
`Scriptname Alias extends ScriptObject Native Hidden`

#### Event: OnAliasInit
`Event OnAliasInit()`

Event received when this alias is initialized and filled - before quest startup stage is run (other aliases on the same quest will also be filled)

#### Event: OnAliasReset
`Event OnAliasReset()`

Event received when the quest owning this alias is reset

#### Event: OnAliasShutdown
`Event OnAliasShutdown()`

Event received when the alias has been shut down (because the quest has been shut down)

Note that the alias will be empty by the time this event is received

#### Event: OnAliasStarted
`Event OnAliasStarted()`

Event received when this alias has been started - after quest startup is run

#### Function: GetOwningQuest
`Quest Function GetOwningQuest() native`

Returns the quest that owns this alias

#### Function: RefillAlias
`Function RefillAlias() native`

Refills this alias. Function won't return until alias has been re-filled.

#### Function: RefillDependentAliases
`Function RefillDependentAliases() native`

Refills the dependent aliases of this alias

#### Function: StartObjectProfiling
`Function StartObjectProfiling() native debugOnly`

Turns on profiling for this specific object and all scripts attached to it - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

#### Function: StopObjectProfiling
`Function StopObjectProfiling() native debugOnly`

Turns off profiling for this specific object and all scripts attached to it - setting doesn't persist across saves

Will do nothing on release console builds, and if the `Papyrus:bEnableProfiling` ini setting is off

#### Function: IsFilled
`bool Function IsFilled()`

checks to see if there is anything in this alias

#### Function: IsSameType
`bool Function IsSameType(Alias AliasToCheck)`

checks to see if the passed in alias is the same type (ReferenceAlias, RefCollectionAlias, or LocationAlias)

#### Function: CopyIntoAlias
`bool Function CopyIntoAlias(Alias TargetAlias, bool SkipIfEmpty = true, bool CopyOver = true)`

Copies contents of this alias over the contents of the `TargetAlias`, if it's the same type (both are ReferenceAlias, both are RefCollectionAliases, both are LocationAliases)

`skipIfEmpty`: if true (default), it will NOT copy if this alias is empty.

`CopyOver`: if true (default), it will copy over contents in `TargetAlias`. If false, it will only copy if `TargetAlias` is empty.

returns `true` if it copied; returns `false` if it did not copy

#### Script: LocationAlias
`Scriptname LocationAlias extends Alias Native Hidden`

##### Function: Clear
`Function Clear() native`

Clears the alias - fails on non-optional aliases

##### Function: GetLocation
`Location Function GetLocation() native`

Get the object reference this alias refers to

##### Function: ForceLocationTo
`Function ForceLocationTo(Location akNewLocation) native`

Forces this alias to the specified location

##### Function: ClearAndRefillAlias
`Function ClearAndRefillAlias()`

first clears, then refills alias (so alias will be empty if nothing is found by `RefillAlias` call)

#### Script: RefCollectionAlias
`Scriptname RefCollectionAlias extends Alias Native Hidden`

##### Event: OnAliasChanged
`Event OnAliasChanged(ObjectReference akObject, bool abRemove)`

Event received when an object has been added/removed to this refcollectionalias.

##### Event: OnActivate
`Event OnActivate(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this reference is activated

##### Event: OnBuilderMenuSelect
`Event OnBuilderMenuSelect(ObjectReference akSenderRef, ActorValue akActorValue)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when the produced resource on an Workshop producer/builder has changed.

##### Event: OnCellAttach
`Event OnCellAttach(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object's parent cell is attached

##### Event: OnCellDetach
`Event OnCellDetach(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object's parent cell is detached

##### Event: OnCellLoad
`Event OnCellLoad(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event received when every object in this object's parent cell is loaded (TODO: Find restrictions)

##### Event: OnClose
`Event OnClose(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is closed

##### Event: OnContainerChanged
`Event OnContainerChanged(ObjectReference akSenderRef, ObjectReference akNewContainer, ObjectReference akOldContainer)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object enters, exits, or changes containers

##### Event: OnCrewAssigned
`Event OnCrewAssigned(ObjectReference akSenderRef, Actor akCrew, ObjectReference akAssignmentRef, ObjectReference akPreviousAssignmentRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a reference has a crew member assigned.

##### Event: OnCrewDismissed
`Event OnCrewDismissed(ObjectReference akSenderRef, Actor akCrew, ObjectReference akPreviousAssignmentRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a reference has a crew member dismissed.

##### Event: OnDestroyed
`Event OnDestroyed(ObjectReference akSenderRef, ObjectReference akDestroyer)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this reference is destroyed

##### Event: OnDestructionStageChanged
`Event OnDestructionStageChanged(ObjectReference akSenderRef, int aiOldStage, int aiCurrentStage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this reference's destruction stage has changed

##### Event: OnEnterFurniture
`Event OnEnterFurniture(ObjectReference akSenderRef, Actor akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this furniture is entered.

##### Event: OnEquipped
`Event OnEquipped(ObjectReference akSenderRef, Actor akActor)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is equipped by an actor

##### Event: OnExitFurniture
`Event OnExitFurniture(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this furniture is exited.

##### Event: OnGrab
`Event OnGrab(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is grabbed by the player

##### Event: OnItemAdded
`Event OnItemAdded(ObjectReference akSenderRef, Form akBaseItem, int aiItemCount, ObjectReference akItemReference, ObjectReference akSourceContainer, int aiTransferReason)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an item is added to this object's inventory. If the item is a persistant reference, akItemReference will point at it - otherwise the parameter will be None. For valid Transfer Reasons please refer to the wiki.

##### Event: OnItemRemoved
`Event OnItemRemoved(ObjectReference akSenderRef, Form akBaseItem, int aiItemCount, ObjectReference akItemReference, ObjectReference akDestContainer, int aiTransferReason)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an item is removed from this object's inventory. If the item is a persistant reference, akItemReference will point at it - otherwise the parameter will be None. For valid Transfer Reasons please refer to the wiki.

##### Event: OnLoad
`Event OnLoad(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event recieved when this object is completely loaded - will be fired every time this object is loaded

##### Event: OnLockStateChanged
`Event OnLockStateChanged(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when the lock on this object changes

##### Event: OnMapMarkerDiscovered
`Event OnMapMarkerDiscovered(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Received when this map marker is discovered

##### Event: OnObjectRepaired
`Event OnObjectRepaired(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an item has been repaired

##### Event: OnObjectDestroyed
`Event OnObjectDestroyed(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event received when an item has been destroyed

##### Event: OnOpen
`Event OnOpen(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is opened

##### Event: OnOutpostItemPowerOff
`Event OnOutpostItemPowerOff(ObjectReference akSenderRef, ObjectReference akPoweredItem)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an Outpost item loses power

##### Event: OnOutpostItemPowerOn
`Event OnOutpostItemPowerOn(ObjectReference akSenderRef, ObjectReference akPoweredItem, ObjectReference akPowerGenerator)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an Outpost item receives power

##### Event: OnPipboyRadioDetection
`Event OnPipboyRadioDetection(ObjectReference akSenderRef, bool abDetected)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event that occurs when the Pipboy enters/leaves the outer-radius of this radio ref

##### Event: OnPowerOn
`Event OnPowerOn(ObjectReference akSenderRef, ObjectReference akPowerGenerator)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a workshop item receives power

##### Event: OnPowerOff
`Event OnPowerOff(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a workshop loses all power

##### Event: OnQuickContainerOpened
`Event OnQuickContainerOpened(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Received if the quick container opens

##### Event: OnRead
`Event OnRead(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object, if a book, is read

##### Event: OnRelease
`Event OnRelease(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is released by the player

##### Event: OnReset
`Event OnReset(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this reference is reset

##### Event: OnScanned
`Event OnScanned(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Received when this object is scanned

##### Event: OnSell
`Event OnSell(ObjectReference akSenderRef, Actor akSeller)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this reference is sold by an actor

##### Event: OnShipDock
`Event OnShipDock(ObjectReference akSenderRef, bool abComplete, SpaceshipReference akDocking, SpaceshipReference akParent)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship initiates and completes docking with a parent

##### Event: OnShipFarTravel
`Event OnShipFarTravel(ObjectReference akSenderRef, Location aDepartureLocation, Location aArrivalLocation, int aState)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship begins or ends far travel - State { Departure = 0, Arrival = 1 }

##### Event: OnShipGravJump
`Event OnShipGravJump(ObjectReference akSenderRef, Location aDestination, int aState)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship grav jump event occurs - State { Initiated = 0, AnimStarted = 1, Completed = 2, Failed = 3 }

##### Event: OnShipLanding
`Event OnShipLanding(ObjectReference akSenderRef, bool abComplete)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship initiates or completes landing

##### Event: OnShipSystemPowerChange
`Event OnShipSystemPowerChange(ObjectReference akSenderRef, ActorValue akSystem, bool abAddPower, bool abDamageRelated)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship system adds or removes power

##### Event: OnShipTakeOff
`Event OnShipTakeOff(ObjectReference akSenderRef, bool abComplete)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship initiates or completes takeoff

##### Event: OnShipUndock
`Event OnShipUndock(ObjectReference akSenderRef, bool abComplete, SpaceshipReference akUndocking, SpaceshipReference akParent)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a ship initiates or completes undocking with a parent

##### Event: OnSpellCast
`Event OnSpellCast(ObjectReference akSenderRef, Form akSpell)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a spell is cast by this object

##### Event: OnTerminalMenuItemRun
`Event OnTerminalMenuItemRun(ObjectReference akSenderRef, int auiMenuItemID, TerminalMenu akTerminalBase, ObjectReference akTerminalRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Received if terminal object has menu item clicked

##### Event: OnTranslationAlmostComplete
`Event OnTranslationAlmostComplete(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when translation is almost complete (from a call to TranslateTo, "almost" is determined by a gamesetting, default is 90% of the way)

##### Event: OnTranslationComplete
`Event OnTranslationComplete(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when translation is complete (from a call to TranslateTo)

##### Event: OnTranslationFailed
`Event OnTranslationFailed(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when translation is aborted (from a call to StopTranslateTo)

##### Event: OnTrapHitStart
`Event OnTrapHitStart(ObjectReference akSenderRef, ObjectReference akTarget, float afXVel, float afYVel, float afZVel, float afXPos, float afYPos, float afZPos, int aeMaterial, bool abInitialHit, int aeMotionType)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event recieved when this starts hitting a target

##### Event: OnTrapHitStop
`Event OnTrapHitStop(ObjectReference akSenderRef, ObjectReference akTarget)`

Event from object reference

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event recieved when this stops hitting a target

##### Event: OnTriggerEnter
`Event OnTriggerEnter(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this trigger volume is entered

##### Event: OnTriggerLeave
`Event OnTriggerLeave(ObjectReference akSenderRef, ObjectReference akActionRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this trigger volume is left

##### Event: OnUnequipped
`Event OnUnequipped(ObjectReference akSenderRef, Actor akActor)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when this object is unequipped by an actor

##### Event: OnUnload
`Event OnUnload(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event recieved when this object is being unloaded - will be fired every time this object is unloaded

##### Event: OnWorkshopCargoLinkChanged
`Event OnWorkshopCargoLinkChanged(ObjectReference akSenderRef, ObjectReference akOldTarget, ObjectReference akNewTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event that is triggered when the target for a cargo link on workshop item changes.

##### Event: OnWorkshopFlyCam
`Event OnWorkshopFlyCam(ObjectReference akSenderRef, bool aStart)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when the player enters or leaves Workshop FlyCam

##### Event: OnWorkshopMode
`Event OnWorkshopMode(ObjectReference akSenderRef, bool aStart)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when the player enters or leaves Workshop Mode

##### Event: OnWorkshopObjectGrabbed
`Event OnWorkshopObjectGrabbed(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when the player grabs an existing object reference for edit while in Workshop mode.

##### Event: OnWorkshopObjectMoved
`Event OnWorkshopObjectMoved(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when an existing workshop item is moved in the world

##### Event: OnWorkshopObjectPlaced
`Event OnWorkshopObjectPlaced(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a workshop item is placed in the world

##### Event: OnWorkshopObjectRemoved
`Event OnWorkshopObjectRemoved(ObjectReference akSenderRef, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a workshop item is removed ( from world and added back to workshop )

##### Event: OnWorkshopOutputLink
`Event OnWorkshopOutputLink(ObjectReference akSenderRef, ObjectReference akSource, ObjectReference akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event received when a new Output Link is created at a Workshop.

##### Event: OnWorkshopNPCTransfer
`Event OnWorkshopNPCTransfer(ObjectReference akSenderRef, Location akNewWorkshop, Keyword akActionKW)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from object reference

Event that occurs when a workshop NPC is directed to move to another settlement

##### Event: OnActorActivatedRef
`Event OnActorActivatedRef(ObjectReference akSenderRef, ObjectReference akActivatedRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor activates a ref

##### Event: OnAffinityEvent
`Event OnAffinityEvent(ObjectReference akSenderRef, AffinityEvent akAffinityEvent, ActorValue akActorValue, GlobalVariable akReactionValue, ObjectReference akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when affinity event is run

##### Event: OnCombatListAdded
`Event OnCombatListAdded(ObjectReference akSenderRef, Actor akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor adds another actor to its combat list.

##### Event: OnCombatListRemoved
`Event OnCombatListRemoved(ObjectReference akSenderRef, Actor akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor removes another actor from its combat list.

##### Event: OnCombatStateChanged
`Event OnCombatStateChanged(ObjectReference akSenderRef, ObjectReference akTarget, int aeCombatState)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this reference's combat state against the target changes

State is as follows:

0 - not in combat

1 - in combat

2 - searching

##### Event: OnCommandModeCompleteCommand
`Event OnCommandModeCompleteCommand(ObjectReference akSenderRef,  int aeCommand, ObjectReference akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the object completes a command in command mode.

Type is as follows:

0 - None

1 - Call

2 - Follow

3 - Move

4 - Attack

5 - Inspect

6 - Retrieve

7 - Stay

8 - Release

9 - Heal

10 - Assign

11 - Ride

12 - Enter

##### Event: OnCommandModeEnter
`Event OnCommandModeEnter(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player begins commanding this object

##### Event: OnCommandModeExit
`Event OnCommandModeExit(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player ends commanding this object

##### Event: OnCommandModeGiveCommand
`Event OnCommandModeGiveCommand(ObjectReference akSenderRef, int aeCommand, ObjectReference akTarget)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player gives object a command in command mode.

Type is as follows:

0 - None

1 - Call

2 - Follow

3 - Move

4 - Attack

5 - Inspect

6 - Retrieve

7 - Stay

8 - Release

9 - Heal

10 - Assign

11 - Ride

12 - Enter

##### Event: OnCompanionDismiss
`Event OnCompanionDismiss(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player dismisses teammate companion

##### Event: OnConsciousnessStateChanged
`Event OnConsciousnessStateChanged(ObjectReference akSenderRef, bool abUnconscious)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor's consciousness state changes

##### Event: OnCripple
`Event OnCripple(ObjectReference akSenderRef, ActorValue akActorValue, bool abCrippled)`

Recieved immeadiately after a limb has become crippled or uncrippled.

##### Event: OnDeferredKill
`Event OnDeferredKill(ObjectReference akSenderRef, Actor akKiller)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor gets a deferred kill added

(they were in deferred kill mode and got "killed")

##### Event: OnDeath
`Event OnDeath(ObjectReference akSenderRef, ObjectReference akKiller)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor finishes dying (only if this alias points at an actor)

##### Event: OnDifficultyChanged
`Event OnDifficultyChanged(ObjectReference akSenderRef, int aOldDifficulty, int aNewDifficulty)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player changes their difficulty

Type is as follows:

0 - Very Easy

1 - Easy

2 - Normal

3 - Hard

4 - Very Hard

5 - Survival

##### Event: OnDying
`Event OnDying(ObjectReference akSenderRef, ObjectReference akKiller)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor begins dying (only if this alias points at an actor)

##### Event: OnEnterBleedout
`Event OnEnterBleedout(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor enters bleedout. (only if this alias points at an actor)

##### Event: OnEnterOutpostBeaconMode
`Event OnEnterOutpostBeaconMode(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player enters Outpost Beacon placeement mode.

##### Event: OnEnterShipInterior
`Event OnEnterShipInterior(ObjectReference akSenderRef, ObjectReference akShip)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor enters a ship interior cell

##### Event: OnEnterSneaking
`Event OnEnterSneaking(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor enters sneaking.

##### Event: OnEscortWaitStart
`Event OnEscortWaitStart(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor is in an Escort procedure and begins waiting for the escorted actor to catch up.

##### Event: OnEscortWaitStop
`Event OnEscortWaitStop(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor is in an Escort procedure and stops waiting because the escorted actor has caught up.

##### Event: OnExitShipInterior
`Event OnExitShipInterior(ObjectReference akSenderRef, ObjectReference akShip)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor exits a ship interior cell

##### Event: OnPlayerFollowerWarp
`Event OnPlayerFollowerWarp(ObjectReference akSenderRef, ObjectReference akFollower)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when a player follower is warped

##### Event: OnGetUp
`Event OnGetUp(ObjectReference akSenderRef, ObjectReference akFurniture)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor leaves the furniture

##### Event: OnHomeShipSet
`Event OnHomeShipSet(ObjectReference akSenderRef, SpaceshipReference akShip, SpaceshipReference akPrevious)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the actors home ship is set.

##### Event: OnOutpostPlaced
`Event OnOutpostPlaced(ObjectReference akSenderRef, ObjectReference akOutpostBeacon)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Received when player placed an outpost beacon

##### Event: OnPlayerFailedPlotRoute
`Event OnPlayerFailedPlotRoute(ObjectReference akSenderRef, int aeFailedPlotReason)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when the player plots a failed starmap route

Type is as follows:

0 - Success

1 - Insufficient Fuel

2 - Out of Range

3 - Unexplored System

##### Event: OnPlayerModifiedShip
`Event OnPlayerModifiedShip(ObjectReference akSenderRef, SpaceshipReference akShip)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when an actor modifies a ship

##### Event: OnItemEquipped
`Event OnItemEquipped(ObjectReference akSenderRef, Form akBaseObject, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor equips something - akReference may be None if object is not persistent (only if this alias points at an actor)

##### Event: OnItemUnequipped
`Event OnItemUnequipped(ObjectReference akSenderRef, Form akBaseObject, ObjectReference akReference)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor unequips something - akReference may be None if object is not persistent (only if this alias points at an actor)

##### Event: OnKill
`Event OnKill(ObjectReference akSenderRef, ObjectReference akVictim)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor kills another

##### Event: OnLocationChange
`Event OnLocationChange(ObjectReference akSenderRef, Location akOldLoc, Location akNewLoc)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor changes from one location to another (only if this alias points at an actor)

##### Event: OnPackageChange
`Event OnPackageChange(ObjectReference akSenderRef, Package akOldPackage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor's package changes (only if this alias points at an actor)

##### Event: OnPackageEnd
`Event OnPackageEnd(ObjectReference akSenderRef, Package akOldPackage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor's package ends (only if this alias points at an actor)

##### Event: OnPackageStart
`Event OnPackageStart(ObjectReference akSenderRef, Package akNewPackage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor starts a new package (only if this alias points at an actor)

##### Event: OnPartialCripple
`Event OnPartialCripple(ObjectReference akSenderRef, ActorValue akActorValue, bool abCrippled)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Recieved immeadiately after the limb of a robot (or other actor whose race allows sub-segment damage) has become (or ceased to be) partially crippled.

##### Event: OnPickLock
`Event OnPickLock(ObjectReference akSenderRef, ObjectReference akLockedRef, bool abCrime, bool abSucceeded, TerminalMenu akLockedTerminalMenu, int aiTerminalMenuItem)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor picks a lock

##### Event: OnPickpocketFailed
`Event OnPickpocketFailed(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when the player fails to pickpocket this actor

##### Event: OnPlayerCompleteResearch
`Event OnPlayerCompleteResearch(ObjectReference akSenderRef, ObjectReference akBench, Location akLocation, ResearchProject akProject)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player completes research

##### Event: OnPlayerCraftItem
`Event OnPlayerCraftItem(ObjectReference akSenderRef, ObjectReference akBench, Location akLocation, Form akCreatedItem)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player crafts an item

##### Event: OnPlayerCreateRobot
`Event OnPlayerCreateRobot(ObjectReference akSenderRef, Actor akNewRobot)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player creates a new robot

##### Event: OnPlayerDialogueTarget
`Event OnPlayerDialogueTarget(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when ref goes into dialogue with player

##### Event: OnPlayerEnterVertibird
`Event OnPlayerEnterVertibird(ObjectReference akSenderRef, ObjectReference akVertibird)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player enters vertibird

##### Event: OnPlayerFallLongDistance
`Event OnPlayerFallLongDistance(ObjectReference akSenderRef, float afDamage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player takes fall damage

##### Event: OnPlayerFireWeapon
`Event OnPlayerFireWeapon(ObjectReference akSenderRef, Form akBaseObject)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player fires a weapon out of combat and based on timer

##### Event: OnPlayerHealTeammate
`Event OnPlayerHealTeammate(ObjectReference akSenderRef, Actor akTeammate)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player heals his teammate

##### Event: OnPlayerItemAdded
`Event OnPlayerItemAdded(ObjectReference akSenderRef, Form akBaseObject, ObjectReference akOwner, ObjectReference akSourceContainer, int aeAcquireType)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when the player gains an item in their inventory

aeAcquireType is one of the following:

0: None

1: Steal

2: Buy

3: Pickpocket

4: Pickup

5: Container

6: Dead body

##### Event: OnPlayerLoadGame
`Event OnPlayerLoadGame(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received immediately after the player has loaded a save game. A good time to check for additional content.

##### Event: OnPlayerLoiteringBegin
`Event OnPlayerLoiteringBegin(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player starts loitering

##### Event: OnPlayerLoiteringEnd
`Event OnPlayerLoiteringEnd(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player stops loitering

##### Event: OnPlayerModArmorWeapon
`Event OnPlayerModArmorWeapon(ObjectReference akSenderRef, Form akBaseObject, ObjectMod akModBaseObject)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player mods a weapon or armor in the menu.

##### Event: OnPlayerModRobot
`Event OnPlayerModRobot(ObjectReference akSenderRef, Actor akRobot, ObjectMod akModBaseObject)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when the player mods a robot

##### Event: OnPlayerSwimming
`Event OnPlayerSwimming(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player starts swimming

##### Event: OnPlayerUseWorkBench
`Event OnPlayerUseWorkBench(ObjectReference akSenderRef, ObjectReference akWorkBench)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player uses a workbench

##### Event: OnRaceSwitchComplete
`Event OnRaceSwitchComplete(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when this actor finishes changing its race

##### Event: OnRecoverFromBleedout
`Event OnRecoverFromBleedout(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event received when an actor exits bleedout. (only if this alias points at an actor)

##### Event: OnSit
`Event OnSit(ObjectReference akSenderRef, ObjectReference akFurniture)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when this actor sits in the furniture

##### Event: OnSpeechChallengeAvailable
`Event OnSpeechChallengeAvailable(ObjectReference akSenderRef, ObjectReference akSpeaker)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player gets a speech challenge in dialogue

##### Event: OnPlayerPlanetSurveyComplete
`Event OnPlayerPlanetSurveyComplete(ObjectReference akSenderRef, Planet akPlanet)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received when player completely surveyed a planet

##### Event: OnPlayerScannedObject
`Event OnPlayerScannedObject(ObjectReference akSenderRef, ObjectReference akScannedRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Received by the player when they scan an object

##### Event: OnPlayerArrested
`Event OnPlayerArrested(ObjectReference akSenderRef,ObjectReference akGuard, Location akLocation, int aeCrimeType )`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player is arrested.

##### Event: OnPlayerAssaultActor
`Event OnPlayerAssaultActor(ObjectReference akSenderRef,ObjectReference akVictim, Location akLocation, bool aeCrime )`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player assaults someone.

##### Event: OnPlayerCrimeGold
`Event OnPlayerCrimeGold(ObjectReference akSenderRef,ObjectReference akVictim, Form akFaction, int aeCrimeGold, int aeCrimeType )`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player gets crimegold .

##### Event: OnPlayerJail
`Event OnPlayerJail(ObjectReference akSenderRef,ObjectReference akGuard, Form akFaction,  Location akLocation,int aeCrimeGold)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player goes to jail.

##### Event: OnPlayerPayFine
`Event OnPlayerPayFine(ObjectReference akSenderRef,ObjectReference akGuard, Form akFaction, int aeCrimeGold)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player pays fine.

##### Event: OnPlayerMurderActor
`Event OnPlayerMurderActor(ObjectReference akSenderRef,ObjectReference akVictim, Location akLocation, bool aeCrime )`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player murders someone.

##### Event: OnPlayerTrespass
`Event OnPlayerTrespass(ObjectReference akSenderRef,ObjectReference akVictim, Location akLocation, bool aeCrime)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player trespassing.

##### Event: OnPlayerBuyShip
`Event OnPlayerBuyShip(ObjectReference akSenderRef, SpaceshipReference akShip)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player buys a ship

##### Event: OnPlayerSellShip
`Event OnPlayerSellShip(ObjectReference akSenderRef, SpaceshipReference akShip)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from actor

Event that is triggered when the player sells a ship

##### Event: OnShipBought
`Event OnShipBought(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event this is triggered when a ship is bought

##### Event: OnShipSold
`Event OnShipSold(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event this is triggered when a ship is sold

##### Event: OnShipSystemDamaged
`Event OnShipSystemDamaged(ObjectReference akSenderRef, ActorValue akSystem, int aBlocksLost, bool aElectromagneticDamage, bool aFullyDamaged)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event that is triggered when one of this spaceship's systems loses a power block due to damage

##### Event: OnShipSystemRepaired
`Event OnShipSystemRepaired(ObjectReference akSenderRef, ActorValue akSystem, int aBlocksGained, bool aElectromagneticDamage)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event that is triggered when one of this spaceship's systems gains a power block due to being repaired

##### Event: OnShipRampDown
`Event OnShipRampDown(ObjectReference akSenderRef)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event recieved when a ship's landing ramp has lowereed all the way and connected to the surrounding navmesh

##### Event: OnShipRefueled
`Event OnShipRefueled(ObjectReference akSenderRef, int aFuelAdded)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event that is triggered when fuel has been added to this spaceship

##### Event: OnShipScan
`Event OnShipScan(ObjectReference akSenderRef, Location aPlanet, ObjectReference[] aMarkersArray)`

Received if the object the alias points at receives the events. The sender of each event is the specific ref or actor in the collection that fired the event

Event from spaceship

Event that is triggered when the player scans a planet with this spaceship

##### Function: AddToFaction
`Function AddToFaction(faction akFaction)`

add all actors in list to specified faction

##### Function: BlockActivation
`Function BlockActivation(bool abBlocked = True, bool abHideActivateText = false)`

block activation on all refs in collection

##### Function: GetActorAt
`Actor Function GetActorAt( int aiIndex )`

convenience function - casts the reference at aiIndex as an actor before returning it

##### Function: GetShipAt
`SpaceshipReference Function GetShipAt( int aiIndex )`

convenience function - casts the reference at aiIndex as an actor before returning it

##### Function: GetRandom
`ObjectReference Function GetRandom()`

return a random reference

##### Function: GetRandomObjects
`ObjectReference[] Function GetRandomObjects(int aiNumberToGet = 0)`

Gets a random number of things from the collection

##### Function: GetFirstOwnedObject
`ObjectReference function GetFirstOwnedObject(Actor actorOwner)`

return (first) owned object in collection

##### Function: EnableAll
`function EnableAll(bool bFadeIn = false)`

Enable everyone in the collection

##### Function: DisableAll
`function DisableAll(bool bFadeOut = false)`

Disable everyone in the collection

##### Function: EvaluateAll
`function EvaluateAll()`

Evaluate the packages of everyone in the collection

##### Function: MoveAllTo
`function MoveAllTo(ObjectReference akTarget)`

Move everyone in collection

##### Function: MoveAllToPackageLocation
`function MoveAllToPackageLocation()`

Move all actors to packages locations.

##### Function: IsOwnedObjectInList
`bool function IsOwnedObjectInList(Actor actorOwner)`

return true if actorOwner owns anything in the collection

##### Function: IsDetectedBy
`bool function IsDetectedBy(Actor detectionTarget)`

return true if detectionTarget is detected by any actor in the collection

##### Function: HasDetectionLOS
`bool function HasDetectionLOS(Actor actorTarget)`

return true if any actor in the collection has detection LOS on actorTarget

##### Function: SetOpen
`Function SetOpen(bool abOpen = true)`

Open or close all refs.

##### Function: Lock
`Function Lock(bool abLock = true, bool abAsOwner = false, bool abTraverseLinkedLockables = true)`

lock/unlock all refs

##### Function: KillAll
`Function KillAll(ObjectReference akKiller = NONE)`

convenience function - kills everything in the collection (ships or actors)

##### Function: StartCombatAll
`Function StartCombatAll(ObjectReference akCombatTarget)`

convenience function - everything in the collection starts combat with target

##### Function: RemoveFromFaction
`Function RemoveFromFaction(faction akFaction)`

remove all actors in list to specified faction

##### Function: RemoveFromAllFactions
`Function RemoveFromAllFactions()`

remove all actors in list from all factions

##### Function: ResetAll
`function ResetAll()`

Reset everyone in the collection

##### Function: SetGhost
`Function SetGhost(bool bSetGhost = True)`

convenenience function - set ghost on everyone

##### Function: SetProtected
`Function SetProtected(bool bSetProtected = true)`

convenience function - sets/clears Protected on everyone

##### Function: SetEssential
`Function SetEssential(bool bSetEssential = true)`

convenience function - sets/clears Essential on everyone

##### Function: StopCombat
`Function StopCombat()`

convenience function - stops combat on everyone

##### Function: StopCombatAlarm
`Function StopCombatAlarm()`

convenience function - stop combat alarm on everyone

##### Function: AddRefCollection
`Function AddRefCollection(RefCollectionAlias refCollectionAliasToAdd)`

Adds the contents of the passed-in collection alias to this one

##### Function: RemoveRefCollection
`Function RemoveRefCollection(RefCollectionAlias refCollectionAliasToRemove)`

Removes the contents of the passed-in collection alias from this one

##### Function: AddArray
`Function AddArray(ObjectReference[] refArrayToAdd)`

add an array of references to a collection

##### Function: GetCountDead
`int Function GetCountDead()`

Get count of dead actors in Collection

##### Function: GetCountDeadOr3DUnloaded
`int Function GetCountDeadOr3DUnloaded()`

Get count of dead actors and/or unloaded refs in Collection

##### Function: GetCountAliveAnd3DLoaded
`int Function GetCountAliveAnd3DLoaded()`

Get count of dead actors and unloaded refs in Collection

##### Function: GetCountDisabled
`int Function GetCountDisabled()`

Get count of disabled refs in Collection

##### Function: RemoveDisabled
`int Function RemoveDisabled()`

remove disabled refs in Collection

returns number of refs removed

##### Function: SetValue
`function SetValue(ActorValue akActorValue, float fValue)`

set an actor value on all refs in the collection

##### Function: LinkCollectionTo
`bool function LinkCollectionTo(RefCollectionAlias LinkedRefCollectionAlias, keyword LinkKeyword = none, bool WrapLinks = false)`

Link this RefCollectionAlias to another refCollectionAlias with this keyword.

Limited by the number of objects in the refCollectionAlias it is called on

If wrapLinks == true : this will not be limited by the link target, but will wrap around to the top of that list

##### Function: SetUnconscious
`function SetUnconscious(bool abUnconscious = true)`

lvc Set the conscious/unconscious state of a ref collection

##### Function: AddRef
`Function AddRef(ObjectReference akNewRef) native`

Adds the given ref to this ref collection

##### Function: Find
`int Function Find(ObjectReference akFindRef) native`

Finds the specified reference in the collection. Returns a negative value if not found.

##### Function: GetArray
`ObjectReference[] Function GetArray() native`

Gets an array of all refs in the collection

##### Function: GetActorArray
`Actor[] Function GetActorArray() native`

Gets an array of all actors in the collection

##### Function: GetAt
`ObjectReference Function GetAt( int aiIndex ) native`

Gets the ref at the given index in the collection

##### Function: GetCount
`int Function GetCount() native`

Gets the count of refs in the collection

##### Function: RemoveAll
`Function RemoveAll( ) native`

Empties all refs from the collection

##### Function: RemoveRef
`Function RemoveRef(ObjectReference akRemoveRef ) native`

Takes the specific ref out of the collection

#### Script: ReferenceAlias
`Scriptname ReferenceAlias extends Alias Native Hidden`

### Script: Form
`Scriptname Form extends ScriptObject Native Hidden`

#### Script: Action
`Scriptname Action extends Form Native Hidden`

#### Script: Activator
`Scriptname Activator extends Form Native Hidden`

##### Function: IsRadio
bool Function IsRadio() Native

Returns whether this activator is a radio or not

##### Script: Flora
`Scriptname Flora extends Activator Native Hidden`

##### Script: Furniture
`Scriptname Furniture extends Activator Native Hidden`

###### Function: GetAssociatedForm
Form Function GetAssociatedForm() native

Get the associated form for this furniture

##### Script: TalkingActivator
`Scriptname TalkingActivator extends Activator Native Hidden`

#### Script: ActorBase
`Scriptname ActorBase extends Form Native Hidden`

#### Script: ActorValue
`Scriptname ActorValue extends Form Native Hidden`

#### Script: AffinityEvent
`Scriptname AffinityEvent extends Form Native Hidden`

#### Script: Ammo
`Scriptname Ammo extends Form Native Hidden`

#### Script: Armor
`Scriptname Armor extends Form Native Hidden`

#### Script: AssociationType
`Scriptname AssociationType extends Form Native Hidden`

#### Script: Book
`Scriptname Book Extends Form Native Hidden`

#### Script: CameraShot
`Scriptname CameraShot extends Form Native Hidden`

#### Script: Cell
`Scriptname Cell extends Form Native Hidden`

#### Script: Challenge
`Scriptname Challenge extends Form native hidden`

#### Script: Class
`Scriptname Class extends Form Native Hidden`

#### Script: CombatStyle
`Scriptname CombatStyle extends Form Native Hidden`

#### Script: ConditionForm
`Scriptname ConditionForm extends Form Native Hidden`

#### Script: Container
`Scriptname Container extends Form Native Hidden`

#### Script: Curve
`Scriptname Curve extends Form Native Hidden`

#### Script: Door
`Scriptname Door extends Form Native Hidden`

#### Script: EffectShader
`Scriptname EffectShader extends Form Native Hidden`

#### Script: Enchantment
`Scriptname Enchantment extends Form Native Hidden`

#### Script: Explosion
`Scriptname Explosion extends Form Native Hidden`

#### Script: Faction
`Scriptname Faction extends Form Native Hidden`

#### Script: FormList
`Scriptname FormList extends Form Native Hidden`

#### Script: GameplayOption
`Scriptname GameplayOption extends Form Native Hidden`

#### Script: GlobalVariable
`Scriptname GlobalVariable extends Form Native Hidden`

#### Script: Hazard
`Scriptname Hazard extends Form Native Hidden`

#### Script: HeadPart
`Scriptname HeadPart Extends Form Native Hidden`

#### Script: Idle
`Scriptname Idle extends Form Native Hidden`

#### Script: IdleMarker
`Scriptname IdleMarker extends Form Native Hidden`

#### Script: ImageSpaceModifier
`Scriptname ImageSpaceModifier extends Form Native Hidden`

#### Script: ImpactDataSet
`Scriptname ImpactDataSet extends Form Native Hidden`

#### Script: Ingredient
`Scriptname Ingredient extends Form Native Hidden`

#### Script: InstanceNamingRules
`Scriptname InstanceNamingRules extends Form Native Hidden`

#### Script: Keyword
`Scriptname Keyword Extends Form Native Hidden`

##### Script: LocationRefType
`Scriptname LocationRefType extends Keyword Native Hidden`

#### Script: LegendaryItem
`Scriptname LegendaryItem extends Form native hidden`

#### Script: LeveledActor
`Scriptname LeveledActor extends Form Native Hidden`

#### Script: LeveledItem
`Scriptname LeveledItem extends Form Native Hidden`

#### Script: LeveledSpaceshipBase
`Scriptname LeveledSpaceshipBase extends Form Native Hidden`

#### Script: LeveledSpell
`Scriptname LeveledSpell extends Form Native Hidden`

#### Script: Light
`Scriptname Light extends Form Native Hidden`

#### Script: Location
`Scriptname Location extends Form Native Hidden`

#### Script: MagicEffect
`Scriptname MagicEffect extends Form Native Hidden`

#### Script: Message
`Scriptname Message extends Form Native Hidden`

#### Script: MiscObject
`Scriptname MiscObject extends Form Native Hidden`

##### Script: ConstructibleObject
`Scriptname ConstructibleObject extends MiscObject Native Hidden`

##### Script: Key
`Scriptname Key extends MiscObject Native Hidden`

##### Script: SoulGem
`Scriptname SoulGem extends MiscObject Native Hidden`

#### Script: MusicType
`Scriptname MusicType extends Form Native Hidden`

#### Script: Note
`Scriptname Note Extends Form Native Hidden`

#### Script: ObjectMod
`Scriptname ObjectMod extends Form Native Hidden`

#### Script: ObjectReference
`Scriptname ObjectReference extends Form Native Hidden`

##### Script: Actor
`Scriptname Actor extends ObjectReference Native Hidden`

##### Script: SpaceshipReference
`Scriptname SpaceshipReference extends ObjectReference Native Hidden`

#### Script: Outfit
`Scriptname Outfit extends Form Native Hidden`

#### Script: Package
`Scriptname Package extends Form Native Hidden`

#### Script: PackIn
`Scriptname PackIn extends Form Native Hidden`

#### Script: Perk
`Scriptname Perk extends Form Native Hidden`

#### Script: Planet
`Scriptname Planet extends Form Native Hidden`

#### Script: Potion
`Scriptname Potion extends Form Native Hidden`

#### Script: Projectile
`Scriptname Projectile extends Form Native Hidden`

#### Script: Quest
`Scriptname Quest extends Form Native Hidden`

#### Script: Race
`Scriptname Race extends Form Native Hidden`

#### Script: ResearchProject
`Scriptname ResearchProject extends Form Native Hidden`

#### Script: Resource
`Scriptname Resource extends Form Native Hidden`

#### Script: Scene
`Scriptname Scene extends Form Native Hidden`

#### Script: Scroll
`Scriptname Scroll extends Form Native Hidden`

#### Script: ShaderParticleGeometry
`Scriptname ShaderParticleGeometry extends Form Native Hidden`

#### Script: Shout
`Scriptname Shout extends Form Native Hidden`

#### Script: SpaceshipBase
`Scriptname SpaceshipBase Extends Form Native Hidden`

#### Script: SpeechChallengeObject
`Scriptname SpeechChallengeObject extends Form Native Hidden`

#### Script: Spell
`Scriptname Spell extends Form Native Hidden`

#### Script: Static
`Scriptname Static Extends Form Native Hidden`

##### Script: MovableStatic
`Scriptname MovableStatic Extends Static Native Hidden`

#### Script: Terminal
`Scriptname Terminal extends Form Native Hidden`

#### Script: TerminalMenu
`Scriptname TerminalMenu extends Form Native Hidden`

#### Script: TextureSet
`Scriptname TextureSet extends Form Hidden Native`

#### Script: Topic
`Scriptname Topic extends Form Native Hidden`

#### Script: TopicInfo
`Scriptname TopicInfo extends Form Native Hidden`

#### Script: VisualEffect
`Scriptname VisualEffect extends Form Native Hidden`

#### Script: VoiceType
`Scriptname VoiceType extends Form Native Hidden`

#### Script: Weapon
`Scriptname Weapon extends Form Native Hidden`

#### Script: Weather
`Scriptname Weather extends Form Native Hidden`

#### Script: WordOfPower
`Scriptname WordOfPower Extends Form Native Hidden`

#### Script: WorldSpace
`Scriptname WorldSpace extends Form Native Hidden`

#### Script: WwiseEvent
`Scriptname WwiseEvent extends Form Native Hidden`

### Script: InputEnableLayer
`Scriptname InputEnableLayer extends ScriptObject Native Hidden`

This is a single layer of input enable/disable. The end result of all layers in the game determine the actual state of the player's controls.

#### Function: Create
`InputEnableLayer Function Create() Native Global`

Creates a new input enable layer and returns it. These are limited, so make sure to dispose of it when you're done (by setting variables to None)

#### Function: Delete
`Function Delete() Native`

Force-deletes this input layer. Any variable pointing at this layer will become invalid and it should also clear any disables this layer had (unless code, for some reason, is keeping it alive).

#### Function: DisablePlayerControls
`Function DisablePlayerControls(bool abMovement = true, bool abFighting = true, bool abCamSwitch = false, bool abLooking = false, bool abSneaking = false, bool abMenu = true, bool abActivate = true, bool abJournalTabs = false, bool abVATS = true, bool abFavorites = true, bool abRunning = false) Native`

Disables the user's controls

#### Function: EnableActivate
`Function EnableActivate(bool abEnable = true) Native`

Enables/disables the player's ability to activate objects

#### Function: EnableVATS
`Function EnableVATS(bool abEnable = true) Native`

Enables/disables the player's VATS

#### Function: EnableCamSwitch
`Function EnableCamSwitch(bool abEnable = true) Native`

Enables/disables the player's ability to switch the camera between 1st and 3rd person

#### Function: EnableFarTravel
`Function EnableFarTravel(bool abEnable = true) Native`

Enables/disables the player's ability to far travel in a spaceship

#### Function: EnableFastTravel
`Function EnableFastTravel(bool abEnable = true) Native`

Enables/disables the player's ability to fast travel

#### Function: EnableFavorites
`Function EnableFavorites(bool abEnable = true) Native`

Enables/disables the player's ability to open the Favorites menu

#### Function: EnableGravJump
`Function EnableGravJump(bool abEnable = true) Native`

Enables/disables the player's ability to grav jump in a spaceship

#### Function: EnableTakeoff
`Function EnableTakeoff(bool abEnable = true) Native`

Enables/disables the player's ability to take off in a spaceship

#### Function: EnableFighting
`Function EnableFighting(bool abEnable = true) Native`

Enables/disables the player's ability to fight

#### Function: EnableJournal
`Function EnableJournal(bool abEnable = true) Native`

Enables/disables the player's ability to use the journal menu

#### Function: EnableJumping
`Function EnableJumping(bool abEnable = true) Native`

Enables/disables the player's ability to jump (Note: Movement disable/enable also touches this)

#### Function: EnableLocationDiscovery
`Function EnableLocationDiscovery(bool abEnable = true) Native`

Enables/disables the player's ability to discover new locations

#### Function: EnableLooking
`Function EnableLooking(bool abEnable = true) Native`

Enables/disables the player's ability to look around

#### Function: EnableMenu
`Function EnableMenu(bool abEnable = true) Native`

Enables/disables the player's ability to use the main menu

#### Function: EnableMovement
`Function EnableMovement(bool abEnable = true) Native`

Enables/disables the player's ability to move

#### Function: EnableRunning
`Function EnableRunning(bool abEnable = true) Native`

Enables/disables the player's ability to run
  
#### Function: EnableSprinting
`Function EnableSprinting(bool abEnable = true) Native`

Enables/disables the player's ability to sprint

#### Function: EnableZKey
`Function EnableZKey(bool abEnable = true) Native`

Enables/disables the player's ability to z-key

#### Function: EnableHandscanner
`Function EnableHandscanner(bool abEnable = true) Native`

Enables/disables the player's ability to use the handscanner

#### Function: EnablePlayerControls
`Function EnablePlayerControls(bool abMovement = true, bool abFighting = true, bool abCamSwitch = true, bool abLooking = true, bool abSneaking = true, bool abMenu = true, bool abActivate = true, bool abJournalTabs = true, bool abVATS = true, bool abFavorites = true, bool abRunning = true) Native`

Enables the user's controls

#### Function: EnableInventoryMenuAccess
`Function EnableInventoryMenuAccess(bool aEnable = true) Native`

Enable/Disable access to the inventory menu from the data menu

#### Function: EnableSneaking
`Function EnableSneaking(bool abEnable = true) Native`

Enables/disables the player's ability to sneak

#### Function: IsActivateEnabled
`bool Function IsActivateEnabled() Native`

Returns whether activation is enabled on this layer

#### Function: IsVATSEnabled
`bool Function IsVATSEnabled() Native`

Returns whether VATS is enabled on this layer

#### Function: IsCamSwitchEnabled
`bool Function IsCamSwitchEnabled() Native`

Returns whether camera switch is enabled on this layer

#### Function: IsFarTravelEnabled
`bool Function IsFarTravelEnabled() Native`

Returns whether far travel is enabled on this layer

#### Function: IsFastTravelEnabled
`bool Function IsFastTravelEnabled() Native`

Returns whether fast travel is enabled on this layer

#### Function: IsFavoritesEnabled
`bool Function IsFavoritesEnabled() Native`

Returns whether the Favorites menu is enabled on this layer

#### Function: IsGravJumpEnabled
`bool Function IsGravJumpEnabled() Native`

Returns whether grav jump is enabled on this layer

#### Function: IsTakeoffEnabled
`bool Function IsTakeoffEnabled() Native`

Returns whether ship takeoff is enabled on this layer

#### Function: IsFightingEnabled
`bool Function IsFightingEnabled() Native`

Returns whether fighting is enabled on this layer

#### Function: IsJournalEnabled
`bool Function IsJournalEnabled() Native`

Returns whether the journal menu is enabled on this layer

#### Function: IsJumpingEnabled
`bool Function IsJumpingEnabled() Native`

Returns whether jumping is enabled on this layer (Note: Movement also controls this)

#### Function: IsLocationDiscoveryEnabled
`bool Function IsLocationDiscoveryEnabled() native`

Returns whether location discovery is enabled on this layer

#### Function: IsLookingEnabled
`bool Function IsLookingEnabled() Native`

Returns whether looking is enabled on this layer

#### Function: IsMenuEnabled
`bool Function IsMenuEnabled() Native`

Returns whether the menu is enabled on this layer

#### Function: IsMovementEnabled
`bool Function IsMovementEnabled() Native`

Returns whether movement is enabled on this layer

#### Function: IsRunningEnabled
`bool Function IsRunningEnabled() Native`

Returns whether running is enabled on this layer

#### Function: IsSprintingEnabled
`bool Function IsSprintingEnabled() Native`

Returns whether sprinting is enabled on this layer

#### Function: IsZKeyEnabled
`bool Function IsZKeyEnabled() Native`

Returns whether z-key is enabled on this layer

#### Function: IsHandscannerEnabled
`bool Function IsHandscannerEnabled() Native`

Returns whether the handscanner is enabled on this layer

#### Function: IsSneakingEnabled
`bool Function IsSneakingEnabled() Native`

Returns whether sneaking is enabled on this layer

#### Function: IsInventoryMenuAccessEnabled
`bool Function IsInventoryMenuAccessEnabled() Native`

Returns whether access to the inventory menu is enabled on this layer

#### Function: Reset
`Function Reset() Native`

Re-enables all controls currently disabled on this layer

## Script: Utility
`Scriptname Utility Native Hidden`

### Function: CallGlobalFunction
`Var Function CallGlobalFunction(string asScriptName, string asFuncName, Var[] aParams) native global`

Calls a global function specified by name. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function or script type are not valid or don't exist

### Function: CallGlobalFunctionNoWait
`Function CallGlobalFunctionNoWait(string asScriptName, string asFuncName, Var[] aParams) native global`

Calls a global function specified by name without waiting for it to return. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function or script type are not valid or don't exist

### Function: GameTimeToString
`string Function GameTimeToString(float afGameTime) native global`

Converts a float game time (in terms of game days passed) to a string detailing the date and time it represents in "MM/DD/YYYY HH:MM" format. A 24-hour clock is used, and the function is latent (due to issues in the current architecture with returning strings from code)

### Function: GetCurrentGameTime
`float Function GetCurrentGameTime() native global`

Obtains the current game time in terms of game days passed (same as the global variable)

### Function: GetCurrentRealTime
`float Function GetCurrentRealTime() native global`

Obtains the number of seconds since the application started (the same timer that WaitMenuPause uses)

Does not take into account menu-paused, or VM frozen time

Most useful for determining how long something took to run

### Function: GetCurrentStackID
`int Function GetCurrentStackID() native global debugOnly`

Obtains the ID number of the current running stack

### Function: IntToHex
`String Function IntToHex(int IntID) global native`

Int to Hex converter. General use, but mainly for converting GetFormID which returns an Int to get the Hex ID

### Function: IsGameMenuPaused
`bool Function IsGameMenuPaused() native global`

Returns whether the game is currently in menu-paused or not

### Function: RandomFloat
`float Function RandomFloat(float afMin = 0.0, float afMax = 1.0) native global`

Generates a random floating point number between afMin and afMax (inclusive)

### Function: RandomFloatsFromSeed
`float[] Function RandomFloatsFromSeed(int aiSeed, int aiCount, float afMin = 0.0, float afMax = 1.0) native global`

Generates an array of pseudorandom floating point numbers from a specific seed between afMin and afMax (inclusive)

### Function: RandomInt
`int Function RandomInt(int aiMin = 0, int aiMax = 100) native global`

Generates a random integer between aiMin and aiMax (inclusive)

### Function: RandomIntsFromSeed
`int[] Function RandomIntsFromSeed(int aiSeed, int aiCount, int aiMin = 0, int aiMax = 100) native global`

Generates an array of pseudorandom integer numbers from a specific seed between aiMin and aiMax (inclusive)

### Function: SetINIFloat
`function SetINIFloat(string ini, float value) native global debugOnly`

Set the given INI by type

### Function: SetINIInt
`function SetINIInt(string ini, int value) native global debugOnly`

Set the given INI by type

### Function: SetINIBool
`function SetINIBool(string ini, bool value) native global debugOnly`

Set the given INI by type

### Function: SetINIString
`function SetINIString(string ini, string value) native global debugOnly`

Set the given INI by type

### Function: SplitStringChars
`int[] Function SplitStringChars(string aString) native global`

String parsing functions

### Function: Wait
`Function Wait(float afSeconds) native global`

Waits for the specified amount of time (latent). Timer will not run during menu mode

### Function: WaitGameTime
`Function WaitGameTime(float afHours) native global`

Waits for the specified amount of game time (latent)

### Function: WaitMenuPause
`Function WaitMenuPause(float afSeconds) native global`

Waits for the specified amount of time (latent) - Timer WILL run during menu mode

`Frame rate capture function - only available in beta version`

### Function: CaptureFrameRate
`string Function CaptureFrameRate(int numFrames) native global debugOnly`

Frame rate capture function - only available in beta version

Gets you a string describing the frame rate for a certain number of frames

(String will be no longer than 1K characters long, separated by commas)

### Function: EnterTestData
`Function EnterTestData(string astestType, string astestMatter, string astestDetails, string astestResultContext, string astestResult) native global debugOnly`

Frame rate capture function - only available in beta version

Sends the passed in test data to the tests website.

### Function: PostStartUpTimes
`Function PostStartUpTimes() native global debugOnly`

Sends the start up times to the tests website.

Frame rate capture function - only available in beta version

### Function: StartFrameRateCapture
`Function StartFrameRateCapture() native global debugOnly`

Starts or ends a frame rate capture -- then you can get the min or max since frame capture started at any time

Frame rate capture function - only available in beta version

### Function: EndFrameRateCapture
`Function EndFrameRateCapture() native global debugOnly`

Starts or ends a frame rate capture -- then you can get the min or max since frame capture started at any time

Frame rate capture function - only available in beta version

### Function: GetAverageFrameRate
`float Function GetAverageFrameRate() native global debugOnly`

Frame rate capture function - only available in beta version

### Function: GetMinFrameRate
`float Function GetMinFrameRate() native global debugOnly`

Frame rate capture function - only available in beta version

### Function: GetMaxFrameRate
`float Function GetMaxFrameRate() native global debugOnly`

Frame rate capture function - only available in beta version

### Function: GetCurrentMemory
`string Function GetCurrentMemory() native global debugOnly`

Must be called first, it sets up the memory stats used by the other functions

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetCount
`int Function GetBudgetCount() native global debugOnly`

Memory tracking function - only available if memory tracking is turned on

### Function: GetCurrentBudget
`string Function GetCurrentBudget(int aiBudgetNumber) native global debugOnly`

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetLimit
`string Function GetBudgetLimit(int aiBudgetNumber) native global debugOnly`

Memory tracking function - only available if memory tracking is turned on

### Function: OverBudget
`bool Function OverBudget(int aiBudgetNumber) native global debugOnly`

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetName
`string Function GetBudgetName(int aiBudgetNumber) native global debugOnly`

Memory tracking function - only available if memory tracking is turned on

### Function: ExpiryDay
`float Function ExpiryDay(float DaysFromNow, Planet LocalPlanet = none, float MaxUniversalDays = -1.0, float FutureStartDay = -1.0) global`

returns a float representing days in the future from now (in terms of `GameDaysPassed` - where 1 = 24 hours)

`DaysFromNow`: how many days in the future should the expiration date be?

`LocalPlanet`: (optional, ignored if none) will scale DaysFromNow so that it will reflect local day length on planet is if different than universal 24 standard

`MaxUniversalDays`: (optional, ignored if <= 0) - no matter the local day length scale, this is the max (24 hour) days you want to add - useful for tidally locked planets, or planets with exceptionally long days

`FutureStartDay`: (optional, ignored if < GameDaysPassed) - the start day to add DaysFromNow to.

### Function: HasExpiryDayPassed
`bool Function HasExpiryDayPassed(float afExpiryDay) global`

checks to see if the passed in value is less than the current day

### Function: GetHoursUntilLocalHour
`float Function GetHoursUntilLocalHour(float afTargetHourLocal) global`

returns hours until specified LOCAL target hour (local equivalent of 24-hour time, 0.0-24.0)

### Function: GetFirstPlayer
`ObjectReference Function GetFirstPlayer(ObjectReference refToCheck01, ObjectReference refToCheck02, ObjectReference refToCheck03 = NONE, ObjectReference refTocheck04 = NONE) global`

returns first player in list of refs passed in (mainly for use in distance check events)

### Function: GetFirstNonPlayer
`ObjectReference Function GetFirstNonPlayer(ObjectReference refToCheck01, ObjectReference refToCheck02, ObjectReference refToCheck03 = NONE, ObjectReference refTocheck04 = NONE) global`

returns first non-player in list of refs passed in (mainly for use in distance check events)
