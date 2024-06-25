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
        - [Script: Alias](#script-alias)
            - [Script: LocationAlias](#script-locationalias)
            - [Script: RefCollectionAlias](#script-refcollectionalias)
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
Scriptname Debug Native DebugOnly Hidden

; Note that these functions will do nothing in release console builds

### Function: AutomatedTestLogDebug
Function AutomatedTestLogDebug(string asMessage) native global

Logs a debug message to the automated testing logger

### Function: AutomatedTestLogError
Function AutomatedTestLogError(string asMessage) native global

Logs an error message to the automated testing logger

### Function: AutomatedTestLogProgress
Function AutomatedTestLogProgress(string asMessage) native global

Logs a test progress message to the automated testing logger

### Function: CenterOnCell
Function CenterOnCell(string asCellname) native global

COC functionality

### Function: CenterOnCellAndWait
float Function CenterOnCellAndWait(string asCellname) native global

COC functionality

### Function: PlayerMoveToAndWait
float Function PlayerMoveToAndWait(string asDestRef) native global

player.moveto functionality

### Function: CloseUserLog
Function CloseUserLog(string asLogName) native global

Closes the specified user log

### Function: DBSendPlayerPosition
Function DBSendPlayerPosition() native global

Prints out the players position to the database (non-release PC and Xenon builds only)

### Function: DumpAliasData
Function DumpAliasData(Quest akQuest) native global

Dumps all alias fill information for the quest to the AliasDump log in Logs/Script/

### Function: DumpEventRegistrations
Function DumpEventRegistrations(ScriptObject akScript) native global

Dumps all event registrations for the specified script to the Papyrus log

### Function: EnableAI
Function EnableAI(bool abEnable = true) native global

Enable/disable AI processing

### Function: EnableCollisions
Function EnableCollisions(bool abEnable = true) native global

Enable/disable collision detection

### Function: EnableDetection
Function EnableDetection(bool abEnable = true) native global

Enable/disable AI detection

### Function: EnableMenus
Function EnableMenus(bool abEnable = true) native global

Enable/disable menu rendering

### Function: ExecuteConsole
Function ExecuteConsole(string aCommand) native global

Execute the specified console command

### Function: GetConfigName
string Function GetConfigName() native global

Returns the config name

### Function: GetPlatformName
string Function GetPlatformName() native global

Returns the platform name

### Function: GetVersionNumber
string Function GetVersionNumber() native global

Returns the version number string

### Function: MessageBox
Function MessageBox(string asMessageBoxText) native global

Displays an in-game message box

### Function: Notification
Function Notification(string asNotificationText) native global

Displays an in-game notification

### Function: OpenUserLog
bool Function OpenUserLog(string asLogName) native global

Opens a user log - fails if the log is already open

### Function: QuitGame
Function QuitGame() native global

Quits the game

### Function: SetGodMode
Function SetGodMode(bool abGodMode) native global

TGM functionality

### Function: ShowRefPosition
Function ShowRefPosition(ObjectReference arRef) native global

Used to add a tripod to a reference (non-release builds only)

### Function: StartScriptProfiling
Function StartScriptProfiling(string asScriptName) native global

Start profiing a specific script - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: StartStackProfiling
Function StartStackProfiling() native global

Start profiling the calling stack - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: StartStackRootProfiling
Function StartStackRootProfiling(string asScriptName, ScriptObject akObj = None) native global

Starts profiling all stacks that start in the specified script (and object, if any) - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: StopScriptProfiling
Function StopScriptProfiling(string asScriptName) native global

Stop profiling a specific script - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: StopStackProfiling
Function StopStackProfiling() native global

Stop profiling the calling stack - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: StopStackRootProfiling
Function StopStackRootProfiling(string asScriptName, ScriptObject akObj = None) native global

Stop profiling all stacks that start in the specified script (and object, if any) - setting doesn't persist across saves

Will do nothing on release console builds, and if the Papyrus:bEnableProfiling ini setting is off

### Function: Trace
Function Trace(string asTextToPrint, int aiSeverity = 0) native global

Outputs the string to the log
Severity is one of the following:
0 - Info
1 - Warning
2 - Error

### Function: TraceFunction
Function TraceFunction(string asTextToPrint = "Tracing function on request", int aiSeverity = 0) native global

Outputs the current function to the log, including all variable values

### Function: TraceStack
Function TraceStack(string asTextToPrint = "Tracing stack on request", int aiSeverity = 0) native global

Outputs the current stack to the log

### Function: TraceUser
bool Function TraceUser(string asUserLog, string asTextToPrint, int aiSeverity = 0) native global

Outputs the string to a user log - fails if the log hasn't been opened

### Function: TraceConditionalGlobal
Function TraceConditionalGlobal(string TextToPrint, GlobalVariable ShowTrace) Global

As TraceConditional() but checks to make sure the global exists to avoid error messages in the log

### Function: TraceConditional
Function TraceConditional(string TextToPrint, bool ShowTrace, int Severity = 0) Global

Suppressable Trace

As Trace() but takes a second parameter bool ShowTrace (which if false suppresses the message). Used to turn off and on traces that might be otherwise annoying.

### Function: TraceAndBox
Function TraceAndBox(string asTextToPrint, int aiSeverity = 0) global

A convenience function to both throw a message box AND write to the trace log, since message boxes sometimes stack in weird ways and won't show up reliably.

### Function: TraceSelf
Function TraceSelf(ScriptObject CallingScript, string FunctionName, string StringToTrace) global

Convenient way to trace the script name and optional function name as a prefix to the trace string

Note: always pass in SELF as the CallingScript

### Function: TraceLog
bool Function TraceLog(ScriptObject CallingObject, string asTextToPrint, string logName, string SubLogName = "", int aiSeverity = 0, bool bShowNormalTrace = false, bool bShowWarning = false, bool bPrefixTraceWithLogNames = false, bool bPrefixTracesWithCallingObject = true) global

## Script: Game
Scriptname Game Native Hidden

### Function: Function: AddAchievement
Function AddAchievement(int aiAchievementID) native global

Adds the specified achievement to the player's profile

### Function: AddToAvailableCrew
bool Function AddToAvailableCrew(Actor akActor) native global

Adds the specified actor to the player's unassigned crew list

### Function: AddPerkPoints
Function AddPerkPoints(int aiPerkPoints) native global

Add the specified number of perk points to the player

### Function: AddPlayerOwnedShip
Function AddPlayerOwnedShip(SpaceshipReference arRef) native global

Add the specified spaceship to the player's owned ships

### Function: AdvanceSkill
Function AdvanceSkill(string asSkillName, float afMagnitude) native global

Advance the given skill on the player by the provided amount of skill usage

### Function: AreHostileActorsNear
bool Function AreHostileActorsNear() native global

Check if hostile actors are near

### Function: ClearPrison
Function ClearPrison() native global

Clears the prison variables on the player

### Function: ClearTempEffects
Function ClearTempEffects() native global

Clears temp effects from game

### Function: Error
Function Error(string asMessage) native global betaOnly

Issue an error with stack trace to the script log and warning system

### Function: FadeOutGame
Function FadeOutGame(bool abFadingOut, bool abBlackFade, float afSecsBeforeFade, float afFadeDuration, bool abStayFaded = false) native global

Fades out the game to black, or vice versa

### Function: FastTravel
Function FastTravel(ObjectReference akDestination) native global

Fast-travels the player to the specified object's location

### Function: FindClosestReferenceOfType
ObjectReference Function FindClosestReferenceOfType(Form arBaseObject, float afX, float afY, float afZ, float afRadius) native global

Finds the closest reference of a given base object within a given radius of a location

### Function: FindRandomReferenceOfType
ObjectReference Function FindRandomReferenceOfType(Form arBaseObject, float afX, float afY, float afZ, float afRadius) native global

Finds a random reference of a given base object within a given radius of a location

### Function: FindClosestReferenceOfAnyTypeInList
ObjectReference Function FindClosestReferenceOfAnyTypeInList(FormList arBaseObjects, float afX, float afY, float afZ, float afRadius) native global

Finds the closest reference of any base object in the list within a given radius of a location

### Function: FindRandomReferenceOfAnyTypeInList
ObjectReference Function FindRandomReferenceOfAnyTypeInList(FormList arBaseObjects, float afX, float afY, float afZ, float afRadius) native global

Finds a random reference of a any base object in the list within a given radius of a location

### Function: FindClosestReferenceOfTypeFromRef
ObjectReference Function FindClosestReferenceOfTypeFromRef(Form arBaseObject, ObjectReference arCenter, float afRadius) global

Finds the closest reference of a given base object within a given radius of a reference

### Function: FindRandomReferenceOfTypeFromRef
ObjectReference Function FindRandomReferenceOfTypeFromRef(Form arBaseObject, ObjectReference arCenter, float afRadius) global

Finds a random reference of a given base object within a given radius of a reference

### Function: FindClosestReferenceOfAnyTypeInListFromRef
ObjectReference Function FindClosestReferenceOfAnyTypeInListFromRef(FormList arBaseObjects, ObjectReference arCenter, float afRadius) global

Finds the closest reference of a given base object within a given radius of a reference

### Function: FindRandomReferenceOfAnyTypeInListFromRef
ObjectReference Function FindRandomReferenceOfAnyTypeInListFromRef(FormList arBaseObjects, ObjectReference arCenter, float afRadius) global

Finds a random reference of a given base object within a given radius of a reference

### Function: FindClosestActor
Actor Function FindClosestActor(float afX, float afY, float afZ, float afRadius) native global

Finds the closest actor within a given radius of a location (may return dead actors)

### Function: FindClosestLivingActor
Actor Function FindClosestLivingActor(float afX, float afY, float afZ, float afRadius) native global

Finds the closest living actor within a given radius of a location

### Function: FindRandomActor
Actor Function FindRandomActor(float afX, float afY, float afZ, float afRadius) native global

Finds a random actor within a given radius of a location (may return dead actors)

### Function: FindRandomLivingActor
Actor Function FindRandomLivingActor(float afX, float afY, float afZ, float afRadius) native global

Finds a random living actor within a given radius of a location

### Function: FindClosestActorFromRef
Actor Function FindClosestActorFromRef(ObjectReference arCenter, float afRadius) global

Finds the closest actor within a given radius of a reference (may return dead actors)

### Function: FindClosestLivingActorFromRef
Actor Function FindClosestLivingActorFromRef(ObjectReference arCenter, float afRadius) global

Finds the closest living actor within a given radius of a reference

### Function: FindRandomActorFromRef
Actor Function FindRandomActorFromRef(ObjectReference arCenter, float afRadius) global

Finds a random actor within a given radius of a reference (may return dead actors)

### Function: FindRandomLivingActorFromRef
Actor Function FindRandomLivingActorFromRef(ObjectReference arCenter, float afRadius) global

Finds a random living actor within a given radius of a reference

### Function: ForceDisableSSRDirLight
Function ForceDisableSSRDirLight( bool abDisableSSR, bool abDisableDirLight ) native global

Disable SSR, and/or directional lighting. Note: disable state reset after 240 frames if this function is not continually called.

### Function: ForceThirdPerson
Function ForceThirdPerson() native global

Make the player got to 3rd person camera mode

### Function: ForceFirstPerson
Function ForceFirstPerson() native global

Make the player got to 1st person camera mode

### Function: GetXPForLevel
int Function GetXPForLevel(int auiLevel) native global

Return the total amount of XP required to get to the particular level (not the gap between two levels)

### Function: ShowFirstPersonGeometry
Function ShowFirstPersonGeometry( bool abShow = true ) native global

Show the players first person geometry.

### Function: ShowAllMapMarkers
Function ShowAllMapMarkers( ) native global

Show all the map markers on the world map.

### Function: GameplayAutomatedTestComplete
Function GameplayAutomatedTestComplete( bool abSuccessful ) native global DebugOnly

Tell the code that the gameplay automated test has been completed.

### Function: GetAggressionAV
ActorValue Function GetAggressionAV() native global

Get the Aggression Actor Value

### Function: GetAgilityAV
ActorValue Function GetAgilityAV() native global

Get the Agility Actor Value

### Function: GetAllLocations
Location[] Function GetAllLocations() native global

Returns a list of all Locations

### Function: GetMatchingLocations
Location[] function GetMatchingLocations(Location ParentLocation = none, keyword[] WantedKeywords = none, keyword[] UnwantedKeywords = none, LocationRefType[] WantedRefTypes = none, LocationRefType[] UnwantedRefTypes = none,  bool MustFindAllWantedKeywords = true, bool MustNotFindAnyUnwantedKeywords = true, bool MustFindAllWantedRefTypes = true, bool MustNotFindAnyUnwantedRefTypes = true, int LimitOfLocationsToReturn = 0) Global native

 Returns a list of locations matching the following criteria

ParentLocation - if not none, returns only locations which have this as a parent location

WantedKeywords - if not empty, locations must have these keywords

UnwantedKeywords - if not empty, locations must not have these keywords

WantedRefTypes - if not empty, locations must have references with these LocationRefTypes

UnwantedRefTypes - if not empty, locations must not have these RefTypes

MustFindAllWantedKeywords - if true, locations must have ALL of the keywords. If false, location must have AT LEAST ONE of the keywords

MustNotFindAnyUnwantedKeywords - if true, locations must not have ANY of the keywords. If false, location must not have ALL of the keywords present at the same time

MustFindAllWantedRefTypes - if true, locations must have ALL of the RefTypes. If false, location must have AT LEAST ONE of the RefTypes

MustNotFindAnyUnwantedRefTypes - if true, locations must not have ANY of the RefTypes. If false, location must not have ALL of the RefTypes present at the same time

LimitOfLocationsToReturn - if > 0, randomly select this many locations to return. If <= 0, return all matching locations

### Function: GetMatchingLocation
Location function GetMatchingLocation(Location ParentLocation = none, keyword[] WantedKeywords = none, keyword[] UnwantedKeywords = none, LocationRefType[] WantedRefTypes = none, LocationRefType[] UnwantedRefTypes = none,  bool MustFindAllWantedKeywords = true, bool MustNotFindAnyUnwantedKeywords = true, bool MustFindAllWantedRefTypes = true, bool MustNotFindAnyUnwantedRefTypes = true) Global

### Function: GetCameraHeadingAngle
float Function GetCameraHeadingAngle(ObjectReference akTarget) native global

Gets the angle between the camera's heading and the target object in degrees - in the range from -180 to 180

### Function: GetCaps
MiscObject Function GetCaps() global

Returns the caps misc item

### Function: GetCredits
MiscObject Function GetCredits() global

### Function: GetCharismaAV
ActorValue Function GetCharismaAV() native global

Get the Charisma Actor Value

### Function: GetConfidenceAV
ActorValue Function GetConfidenceAV() native global

Get the Confidence Actor Value

### Function: GetDieRoll
int Function GetDieRoll(int MinResult = 1, int NumberOfSides = 100, int DebugDieRoll = -1) global

Get a die roll result

### Function: GetDieRollSuccess
bool Function GetDieRollSuccess(int Chance, int MinResult = 1, int NumberOfSides = 100, int DebugDieRoll = -1, int ForcedDieRoll = -1) global

Get if a die roll result was a success

### Function: GetDifficulty
int Function GetDifficulty() native global

Returns the game's current difficulty

Type is as follows:

0 - Very Easy

1 - Easy

2 - Normal

3 - Hard

4 - Very Hard

5 - Survival w/ Hardcore

### Function: GetEnduranceAV
ActorValue Function GetEnduranceAV() native global

Get the Endurance Actor Value

### Function: GetForm
Form Function GetForm(int aiFormID) native global

Returns the form specified by the ID

### Function: GetFormFromFile
Form Function GetFormFromFile(int aiFormID, string asFilename) native global

Returns the form specified by the ID originating in the given file

### Function: GetGameSettingFloat
float Function GetGameSettingFloat(string asGameSetting) native global

Obtains the value of a float game setting

### Function: GetGameSettingInt
int Function GetGameSettingInt(string asGameSetting) native global

Obtains the value of an int game setting

### Function: GetGameSettingString
string Function GetGameSettingString(string asGameSetting) native global

Obtains the value of a string game setting

### Function: GetGameSettingUInt
int Function GetGameSettingUInt(string asGameSetting) native global

Obtains the value of an unsigned int game setting

### Function: GetGameSettingBool
bool Function GetGameSettingBool(string asGameSetting) native global

Obtains the value of a bool game setting

### Function: GetHealthAV
ActorValue Function GetHealthAV() native global

Get the Health Actor Value

### Function: GetIntelligenceAV
ActorValue Function GetIntelligenceAV() native global

Get the Intelligence Actor Value

### Function: GetLuckAV
ActorValue Function GetLuckAV() native global

Get the Luck Actor Value

### Function: GetInvulnerableAV
ActorValue Function GetInvulnerableAV() native global

Get the Invulnerable Actor Value

### Function: GetPerceptionAV
ActorValue Function GetPerceptionAV() native global

Get the Perception Actor Value

### Function: GetPlayer
Actor Function GetPlayer() native global

Returns the player actor

### Function: GetPlayerActiveQuests
Quest[] Function GetPlayerActiveQuests() native global

Returns a list of quests that are active on the player

### Function: GetPlayerActiveDialogueUnsaidInfo
int[] Function GetPlayerActiveDialogueUnsaidInfo() native global

Returns an array of how many unsaid topics are tied to each dialogue option in the active conversation

### Function: GetPlayerFollowers
Actor[] Function GetPlayerFollowers( ) native global

Returns a list of actors that are following the player (including both those running

a Follow procedure and those flagged by their package to be treated as followers).

### Function: GetPlayerLevel
int Function GetPlayerLevel() global

Returns the player's level

### Function: GetPlayerGrabbedRef
ObjectReference Function GetPlayerGrabbedRef() native global

Returns the reference the player is currently grabbing

### Function: GetPlayerRadioFrequency
float Function GetPlayerRadioFrequency() native global

Returns the current frequency setting of the player's radio

### Function: GetPlayersLastRiddenHorse
Actor Function GetPlayersLastRiddenHorse() native global

Returns the horse last ridden by the player

### Function: GetRealHoursPassed
float Function GetRealHoursPassed() native global

Returns the number of days spent in play

### Function: GetSuspiciousAV
ActorValue Function GetSuspiciousAV() native global

Get the Suspicious Actor Value

### Function: GetStrengthAV
ActorValue Function GetStrengthAV() native global

Get the Strength Actor Value

### Function: GivePlayerCaps
Function GivePlayerCaps(int nCaps) global

Adds a specified amount of caps to the player

### Function: HideContrabandScanWarning
Function HideContrabandScanWarning(bool abSkipCompletionAnim = false, bool abWasDetectionEvaded = false) native global

Hides the Contraband Scan Warning, skipping or completing the scan as a success or failure.

If abSkipCompletionAnim is true, abWasDetectionEvaded will be ignored.

### Function: HideHudMenus
Function HideHudMenus() native global

Hides the hud and spaceship hud menus.

### Function: RemovePlayerCaps
Function RemovePlayerCaps(int nCaps) global

Removes a specified amount of caps from the player

### Function: IncrementSkill
Function IncrementSkill(ActorValue akActorValue, int aiCount = 1) native global

Increment the given skill on the player by the given number of points

### Function: IncrementStat
Function IncrementStat(string asStatName, int aiModAmount = 1) native global

Modifies the specified MiscStat by the given amount.

### Function: IsActivateControlsEnabled
bool Function IsActivateControlsEnabled() native global

Are the activation controls enabled?

### Function: IsAutomatedTestControllingPlayerInProgress
bool Function IsAutomatedTestControllingPlayerInProgress() native global DebugOnly

Is there an automated test controlling the player (bot) running currently?

### Function: IsVATSControlsEnabled
bool Function IsVATSControlsEnabled() native global

Are the VATS controls enabled?

### Function: IsVATSPlaybackActive
bool Function IsVATSPlaybackActive() native global

Is VATS playback active?

### Function: IsCamSwitchControlsEnabled
bool Function IsCamSwitchControlsEnabled() native global

Are the camera switch controls enabled?

### Function: IsFarTravelControlsEnabled
bool Function IsFarTravelControlsEnabled() native global

Is ship far travel enabled?

### Function: IsFastTravelControlsEnabled
bool Function IsFastTravelControlsEnabled() native global

Is fast travel controls enabled? Returns false if EnableFastTravel(false) has been called

### Function: IsFastTravelEnabled
bool Function IsFastTravelEnabled() native global

Is fast travel enabled?

### Function: IsFavoritesControlsEnabled
bool Function IsFavoritesControlsEnabled() native global

Is favorites menu enabled?

### Function: IsGravJumpControlsEnabled
bool Function IsGravJumpControlsEnabled() native global

Is ship grav jump enabled?

### Function: IsGuardPursuingPlayer
bool Function IsGuardPursuingPlayer() native global

are any guards pursuing the player for crime?

### Function: IsTakeoffControlsEnabled
bool Function IsTakeoffControlsEnabled() native global

Is ship takeoff enabled?

### Function: IsFightingControlsEnabled
bool Function IsFightingControlsEnabled() native global

Are the fighting controls enabled?

### Function: IsJournalControlsEnabled
bool Function IsJournalControlsEnabled() native global

Are the journal menu controls enabled?

### Function: IsJumpingControlsEnabled
bool Function IsJumpingControlsEnabled() native global

Are the jumping controls enabled? (Note: Movement also enables/disables jumping)

### Function: IsLookingControlsEnabled
bool Function IsLookingControlsEnabled() native global

Are the looking controls enabled?

### Function: IsMenuControlsEnabled
bool Function IsMenuControlsEnabled() native global

Are the menu controls enabled?

### Function: IsMovementControlsEnabled
bool Function IsMovementControlsEnabled() native global

Are the movement controls enabled?

### Function: IsPluginInstalled
bool Function IsPluginInstalled(string asName) native global

Is the specified plugin (esm or esp) installed?

### Function: IsPlayerInDialogue
bool Function IsPlayerInDialogue() native global

Is the player currently considered in dialogue?

### Function: IsPlayerInMessageBox
bool Function IsPlayerInMessageBox() native global

Is the player currently being displayed a message box?

### Function: IsPlayerInRadioRange
bool Function IsPlayerInRadioRange(float afFrequency) native global

Is the player within the outer radius of a transmitter using the given frequency?

### Function: IsPlayerListening
bool Function IsPlayerListening(float afFrequency) native global

Is the player actively listening to a transmitter using the given frequency.

(Pipboy is on, set to a frequency that would receive the transmission, and within the transmitter's outer radius.)

### Function: IsPlayerLoitering
bool Function IsPlayerLoitering() native global

Is the player loitering

### Function: IsPlayerSpaceshipOwner
bool Function IsPlayerSpaceshipOwner(SpaceshipReference arRef) native global

Is the player an owner of this spaceship reference

### Function: IsPlayerRadioOn
bool Function IsPlayerRadioOn() native global

Is the player's radio currently on?

### Function: IsResearchComplete
bool Function IsResearchComplete( ResearchProject akResearchProject ) native global

has the player completed this research project

### Function: IsSneakingControlsEnabled
bool Function IsSneakingControlsEnabled() native global

Are the sneaking controls enabled?

### Function: PassTime
Function PassTime(int aiHours) native global

Pass time as if the player has waited the given number of hours.

### Function: PlayBink
Function PlayBink(string asFileName, bool abInterruptible = false, bool abMuteAudio = true, bool abMuteMusic = true, bool abLetterbox = true, bool abIsNewGameBink = false ) native global

Plays a bink video - does not return until bink has finished, use with care!

### Function: PlayBinkNoWait
Function PlayBinkNoWait(string asFileName, bool abInterruptible = false, bool abMuteAudio = true, bool abMuteMusic = true, bool abLetterbox = true, bool abIsNewGameBink = false, bool aPlayDuringLoadingScreen = false) native global

Plays a bink video, use with care!

### Function: PrecacheCharGen
Function PrecacheCharGen() native global

Precaches character gen data.

### Function: PrecacheCharGenClear
Function PrecacheCharGenClear() native global

Clears Precached character gen data.

### Function: PopPlayerTo
bool Function PopPlayerTo(ObjectReference akTarget, float afXOffset = 0.0, float afYOffset = 0.0, float afZOffset = 0.0, bool abMatchRotation = true, bool abCheckForCollision = false) native global

Pops the player to the location of the target without any load or screen fade. Note that the target reference must be in the same cell as the player.

If you have to move the player to a reference in another cell, use MoveTo instead.

### Function: QueryStat
int Function QueryStat(string asStat) native global

Queries the given stat and returns its value

### Function: QuitToMainMenu
Function QuitToMainMenu() native global

Forces the game back to the main menu

### Function: RemoveFromAvailableCrew
Function RemoveFromAvailableCrew(Actor akActor) native global

Removes the specified actor from the player's list of available crew members.

### Function: RemovePlayerOwnedShip
bool Function RemovePlayerOwnedShip(SpaceshipReference arRef) native global

Remove the specified spaceship from the player's owned ships

### Function: RequestAutoSave
Function RequestAutoSave() native global

Request that an auto-save be made

### Function: RequestDialogueSkip
Function RequestDialogueSkip() native global

Request that the dialogue menu skips the current line of dialogue

### Function: RequestDialogueExit
Function RequestDialogueExit() native global

Request that the dialogue menu exits if possible

### Function: RequestDialogueSelect
Function RequestDialogueSelect(int aiIndex) native global

Request to select a dialogue option

### Function: RequestGameplayBotState
Function RequestGameplayBotState(ObjectReference arRef, int aiState) native global

Request to start a state with the target refernece

### Function: RequestMessageBoxSelect
Function RequestMessageBoxSelect(int aiIndex) native global

Request to select a messagebox option

### Function: RequestHUDRolloverRefresh
Function RequestHUDRolloverRefresh() native global

Request that the HUD's rollover refresh itself

### Function: RequestModel
Function RequestModel(string asModelName) native global

Requests the specified model

### Function: RequestSave
Function RequestSave() native global

Request that a normal save be made

### Function: RequestSaveByName
Function RequestSaveByName(string asSaveName) native global DebugOnly

Request that a save with a specific name be made

### Function: CreateStarbornGame
Function CreateStarbornGame() native global

Request that the game resets into NG+ with the current player character

### Function: RewardPlayerXP
Function RewardPlayerXP(int auiXPAmount, bool abDirect = false) native global

Rewards the player with XP, if direct is true, then will ignore various XP adjustments like entry points and intelligence

### Function: ServeTime
Function ServeTime() native global

Has the player serve their prison time

### Function: SetCameraTarget
Function SetCameraTarget(Actor arTarget) native global

Sets the camera target actor

### Function: SetCharGenHUDMode
Function SetCharGenHUDMode(int aiCGHUDMode) native global

Sets or clears CharGen-specific HUD modes.

### Function: SetHandscannerDistortionLevel
Function SetHandscannerDistortionLevel(int aLevel) native global

Sets the distortion level on the handscanner (0-3)

### Function: SetInChargen
Function SetInChargen(bool abDisableSaving, bool abDisableWaiting, bool abShowControlsDisabledMessage) native global

Informs the game whether we are in CharGen or not

### Function: SetPlayerAIDriven
Function SetPlayerAIDriven(bool abAIDriven = true) native global

Enables or disables the AI driven flag on Player

### Function: SetPlayerOnElevator
Function SetPlayerOnElevator(bool abOnElevator= true) native global

Enables or disables the Player on Elevator flag

### Function: TrySetPlayerHomeSpaceShip
bool Function TrySetPlayerHomeSpaceShip(ObjectReference akHomeShip) native global

Attempts to set the player's home ship

### Function: GetPlayerHomeSpaceShip
SpaceshipReference Function GetPlayerHomeSpaceShip() native global

Gets the home ship of the player

### Function: GetPlayerOwnedShips
SpaceshipReference[] Function GetPlayerOwnedShips() native global

Gets spaceships the player owns

### Function: SetPlayerRadioFrequency
Function SetPlayerRadioFrequency(float afFrequency) native global

Sets the player's radio's current frequency

### Function: SetPlayerReportCrime
Function SetPlayerReportCrime(bool abReportCrime = true) native global

Enables or disables  crime reporting on Player

### Function: SetSittingRotation
Function SetSittingRotation(float afValue) native global

Set the players sitting camera rotation - in degrees, offset from the standard angle.

### Function: ShakeCamera
Function ShakeCamera(ObjectReference akSource = None, float afStrength = 0.5, float afDuration = 0.0) native global

Shakes the object from the location of the passed-in object. If none, it will shake the camera from the player's location.

Strength is clamped from 0 to 1

Duration in seconds. By default (0.0) use the game setting.

### Function: ShakeController
Function ShakeController(float afSmallMotorStrength, float afBigMotorStreangth, float afDuration) native global

Shakes the controller for the specified length of time (in seconds). The strength values are clamped from 0 to 1

### Function: SetLocalTime
Function SetLocalTime(float afLocalTime) native global

Rotates the current planet such that the local time will match the specified time

### Function: GetLocalTime
float Function GetLocalTime() native global

Get the local time in normalized 24-hour day scale for this planet

; Shows the Contraband Scan Warning.
; aiChanceToEvadeDetection: an integer representing the percent to evade detection.
; abScanInProgress: a boolean that specifies whether a security scan is in progress.
Function ShowContrabandScanWarning(int aiChanceToEvadeDetection, bool abScanInProgress = false) native global

### Function: ShowCustomWatchAlert
Function ShowCustomWatchAlert(string aAnimName) native global

Shows a custom watch animation on the HUD watch

### Function: ShowFatigueWarningOnHUD
Function ShowFatigueWarningOnHUD() native global

Causes the Fatigue Warning to show on the HUD

### Function: ShowMissionBoardMenu
Function ShowMissionBoardMenu(keyword akFilterByKeyword = None, int iFaction = -1) native global

Opens the mission board menu with an optional keyword parameter to filter the list

### Function: ShowRaceMenu
Function ShowRaceMenu( ObjectReference akMenuTarget = None, int uiMode = 0, ObjectReference akMenuSpouseFemale = None, ObjectReference akMenuSpouseMale = None, ObjectReference akVendor = None ) native global

Displays the race/sex menu

### Function: ShowGalaxyStarMapMenu
Function ShowGalaxyStarMapMenu() native global

Shows the Galaxy Star Map menu.

### Function: ShowTitleSequenceMenu
Function ShowTitleSequenceMenu() native global

### Function: HideTitleSequenceMenu
Function HideTitleSequenceMenu() native global

### Function: StartTitleSequence
Function StartTitleSequence(string asSequenceName) native global

### Function: TriggerScreenBlood
Function TriggerScreenBlood(int aiValue) native global

Trigger screen blood with the given count

### Function: PlayEventCamera
Function PlayEventCamera( CameraShot akCamera, ObjectReference akRef ) native global

Play an event camera

### Function: StartDialogueCameraOrCenterOnTarget
Function StartDialogueCameraOrCenterOnTarget( ObjectReference akCameraTarget = None  ) native global

start dialogue camera if in third person or in dialogue camera or swing the camera to speaker if in 1st

### Function: StopDialogueCamera
Function StopDialogueCamera( bool abConsiderResume = false, bool abSwitchingTo1stP = false ) native global

Stop dialogue camera

### Function: TurnPlayerRadioOn
Function TurnPlayerRadioOn(bool abRadioOn = true) native global

Turns on/off the player's radio

### Function: UsingGamepad
bool Function UsingGamepad() native global

Returns true if we're using a gamepad

### Function: Warning
Function Warning(string asMessage) native global betaOnly

Issue a warning to the script log and warning system

## Script: Math
Scriptname Math Native Hidden

### Function: abs
float Function abs(float afValue) global native

Calculates the absolute value of the passed in value - N for N, and N for (-N)

### Function: acos
float Function acos(float afValue) global native

Calculates the arccosine of the passed in value, returning degrees

### Function: asin
float Function asin(float afValue) global native

Calculates the arcsine of the passed in value, returning degrees

### Function: atan
float Function atan(float afValue) global native

Calculates the arctangent of the passed in value, returning degrees

### Function: Ceiling
int Function Ceiling(float afValue) global native

Calculates the ceiling of the passed in value - the smallest integer greater than or equal to the value

### Function: cos
float Function cos(float afValue) global native

Calculates the cosine of the passed in value (in degrees)

### Function: DegreesToRadians
float Function DegreesToRadians(float afDegrees) global native

Converts degrees to radians

### Function: Floor
int Function Floor(float afValue) global native

Calculates the floor of the passed in value - the largest integer less than or equal to the value

### Function: pow
float Function pow(float x, float y) global native

Calculates x raised to the y power

### Function: RadiansToDegrees
float Function RadiansToDegrees(float afRadians) global native

Converts radians to degrees

### Function: sin
float Function sin(float afValue) global native

Calculates the sine of the passed in value (in degrees)

### Function: sqrt
float Function sqrt(float afValue) global native

Calculate the square root of the passed in value

### Function: tan
float Function tan(float afValue) global native

Calculates the tangent of the passed in value (in degrees)

### Function: Max
float Function Max(float afValue1, float afValue2) global

return the max of the two numbers

### Function: Min
float Function Min(float afValue1, float afValue2) global

return the min of the two numbers

### Function: Clamp
float Function Clamp(float ValueToClamp, float afValueMin, float afValueMax) global

return clamped value

### Function: Normalize
float Function Normalize(float afValue, float afMin, float afMax) global

return a normalized value between 0 and 1

### Function: Round
int Function Round(float afValueToRound) global

rounds away from zero if decimal part is >= 0.5 otherwise rounds towards zero

### Function: ExtractDigit
int Function ExtractDigit(int number, int position, int NonExistentDigit = -1) global

extracts the value of a number at a particular position (0-based, one's place is 0)

examples:

ExtractDigit(567, 0) == 7

ExtractDigit(567, 1) == 6

ExtractDigit(567, 2) == 5

ExtractDigit(567, 999) == -1

ExtractDigit(567, 999, 0) == 0

### Function: HoursAsDays
float Function HoursAsDays(float afHours) global

return a number days for a number of hours - useful for doing math with GameDaysPassed, etc.

### Function: MinutesAsDays
float Function MinutesAsDays(float afMinutes) global

return a number days for a number of minutes - useful for doing math with GameDaysPassed, etc.

### Function: SecondsAsDays
float Function SecondsAsDays(float afSeconds) global

return a number of days for a number of seconds - useful for doing math with GameDaysPassed, etc.

### Function: DaysAsHours
float Function DaysAsHours(float afDays) global

return a number of hours for a number of days - useful for doing math with GameDaysPassed, etc.

### Function: DaysAsMinutes
float Function DaysAsMinutes(float afDays) global

return a number of Minutes for a number of days - useful for doing math with GameDaysPassed, etc.

### Function: DaysAsSeconds
float Function DaysAsSeconds(float afDays) global

return a number of Seconds for a number of days - useful for doing math with GameDaysPassed, etc.

## Script: ScriptObject
Scriptname ScriptObject Native Hidden

### Event: OnActorValueChanged
Event OnActorValueChanged(ObjectReference akObjRef, ActorValue akActorValue)

Event called when an actor value changed for a specified actor and actor value - must register for this event.

### Event: OnActorValueGreaterThan
Event OnActorValueGreaterThan(ObjectReference akObjRef, ActorValue akActorValue)

Event called when an actor value changed for a specified actor and actor value to a value greater than the registration compare value

Must register for this event. Must also re-register everytime it is called.

### Event: OnActorValueLessThan
Event OnActorValueLessThan(ObjectReference akObjRef, ActorValue akActorValue)

Event called when an actor value changed for a specified actor and actor value to a value less than the registration compare value

Must register for this event. Must also re-register everytime it is called.

### Event: OnAffinityEventSent
Event OnAffinityEventSent(AffinityEvent akAffinityEvent, ObjectReference akTarget)

Received when an affinity event is run (after registering)

### Event: OnAnimationEvent
Event OnAnimationEvent(ObjectReference akSource, string asEventName)

Animation event, sent when an object we are listening to hits one of the events we are listening for

### Event: OnAnimationEventUnregistered
Event OnAnimationEventUnregistered(ObjectReference akSource, string asEventName)

Event sent when you have been unregistered from receiving an animation event because the target object's animation graph has been unloaded

### Event: OnBeginState
Event OnBeginState(string asOldState)

Event called after the script's state changes - passing in the old state

Not called on auto states when the script is first initialized

### Event: OnChallengeCompleted
Event OnChallengeCompleted(ObjectReference akOwner, Challenge akChallenge)

Event called when a challenge is completed

### Event: OnDistanceLessThan
Event OnDistanceLessThan(ObjectReference akObj1, ObjectReference akObj2, float afDistance, int aiEventID)

Distance event - sent when the two objects are less then the registered distance apart.

Obj1 and Obj2 are interchangable.

check the event ID to make sure it's the event you're expecting

### Event: OnDistanceGreaterThan
Event OnDistanceGreaterThan(ObjectReference akObj1, ObjectReference akObj2, float afDistance, int aiEventID)

Distance event - sent when the two objects are greater then the registered distance apart.

Obj1 and Obj2 are interchangable.

check the event ID to make sure it's the event you're expecting

### Event: OnEndState
Event OnEndState(string asNewState)

Event called before the script's state changes - passing in the new state

### Event: OnGainLOS
Event OnGainLOS(ObjectReference akViewer, ObjectReference akTarget)

LOS event, sent whenever the viewer first sees the target (after registering)

### Event: OnHit
Event OnHit(ObjectReference akTarget, ObjectReference akAggressor, Form akSource, Projectile akProjectile, bool abPowerAttack, bool abSneakAttack, bool abBashAttack, bool abHitBlocked, string asMaterialName)

Event received when the target is hit by a source (weapon, spell, explosion) or projectile attack (after registering)

### Event: OnInit
Event OnInit()

Event sent as soon as all of the scripts properties have received a value, and before any other event can be received. This should be used to set up any internal variables you have, but keep in mind that the world may not exist or be completely loaded yet.

### Event: OnLostLOS
Event OnLostLOS(ObjectReference akViewer, ObjectReference akTarget)

Lost LOS event, sent whenever the viewer first loses sight of the target (after registering)

### Event: OnMagicEffectApply
Event OnMagicEffectApply(ObjectReference akTarget, ObjectReference akCaster, MagicEffect akEffect)

Event received when a magic affect is being applied to the target (after registering)

### Event: OnMenuOpenCloseEvent
Event OnMenuOpenCloseEvent(string asMenuName, bool abOpening)

Event received when a menu opens/closes

### Event: OnPlayerFastTravel
Event OnPlayerFastTravel()

Received when the player fast travels(after registering)

### Event: OnPlayerSleepStart
Event OnPlayerSleepStart(float afSleepStartTime, float afDesiredSleepEndTime, ObjectReference akBed)

Received when the player sleeps. Start and desired end time are in game time days (after registering)

### Event: OnPlayerSleepStop
Event OnPlayerSleepStop(bool abInterrupted, ObjectReference akBed)

Received when the player stops sleeping - whether naturally or interrupted (after registering)

### Event: OnPlayerTeleport
Event OnPlayerTeleport()

Received when the player teleports (load door, fast travel, moveto) (after registering)

### Event: OnPlayerWaitStart
Event OnPlayerWaitStart(float afWaitStartTime, float afDesiredWaitEndTime)

Received when the player waits. Start and desired end time are in game time days (after registering)

### Event: OnPlayerWaitStop
Event OnPlayerWaitStop(bool abInterrupted)

Received when the player stops waiting - whether naturally or interrupted (after registering)

### Event: OnRadiationDamage
Event OnRadiationDamage(ObjectReference akTarget, bool abIngested)

Event received when a target takes radiation damage

### Event: OnTimer
Event OnTimer(int aiTimerID)

Timer event, sent when a timer on this script expires. The ID of the expired timer is passed in as the parameter. This event is sent only once for each timer that expires.

### Event: OnTimerGameTime
Event OnTimerGameTime(int aiTimerID)

Timer event, sent when a game-time timer on this script expires. The ID of the expired timer is passed in as the parameter. This event is sent only once for each timer that expires.

### Event: OnTrackedStatsEvent
Event OnTrackedStatsEvent(string arStatName, int aiStatValue)

Event received when a tracked stat is updated for the player

### Event: OnStarmapTargetSelectEvent
Event OnStarmapTargetSelectEvent(Location aSite)

Event sent from the Starmap to cue dialogue

### Event: OnPlanetSiteSelectEvent
Event OnPlanetSiteSelectEvent(Location aSite)

Event sent from the PlanetLandingSiteSelectMenu to cue dialogue

### Event: OnTutorialEvent
Event OnTutorialEvent(String asEventName, Message aMessage)

Occurrence of a tutorial-related event

### Event: OnGameplayOptionChanged
Event OnGameplayOptionChanged(GameplayOption[] aChangedOptions)

Occurrence of a GameplayOptionChanged event from the settings menu

### Function: AddInventoryEventFilter
Function AddInventoryEventFilter(Form akFilter) native protected selfonly

Add an inventory event filter to this effect. Item added/removed events matching the specified form (or in the specified form list) will now be let through. A "None" filter will let everything through.

Objects without filters CANNOT receive inventory add/remove events!

### Function: CallFunction
Var Function CallFunction(string asFuncName, Var[] aParams) native

Calls a member function on this script specified by name. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function is not valid or doesn't exist on the object

### Function: CallFunctionNoWait
Function CallFunctionNoWait(string asFuncName, Var[] aParams) native

Calls a member function on this script without waiting for it to return. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function is not valid or doesn't exist on the object

### Function: CancelTimer
Function CancelTimer(int aiTimerID = 0) native protected selfonly

Cancels a pending timer on this script with the specified ID

### Function: CancelTimerGameTime
Function CancelTimerGameTime(int aiTimerID = 0) native protected selfonly

Cancels a pending game-time timer on this script with the specified ID

### Function: GetPropertyValue
Var Function GetPropertyValue(string asPropertyName) native

Gets the value of a property on this script specified by name. Note that the compiler cannot check that the property exists. Will error if the property doesn't exist on the object, or is write-only

### Function: GetState
string Function GetState() protected selfonly

Obtains the script's current state

### Function: GotoState
Function GotoState(string asNewState) protected selfonly

Sets the script's current state, calling the appropriate end/begin state events

### Function: CastAs
ScriptObject Function CastAs(string asScriptName) native

Attempts to cast this object as the specified script. The compiler won't type check this cast, and the cast may fail. But this will allow you to point at the specific script you want without adding a dependency on said script (for when it is part of a mod or DLC that the user may not have installed). If the type doesn't exist or the cast fails it will return None

### Function: PauseTimer
Function PauseTimer(int aiTimerID, bool abPause = true) native protected selfonly

Pause or resume the given timer with aiTimerID

it will attempt to pause if abPause is true or resume if false

If the timer is already in the requested state nothing happens.

### Function: PauseTimerGameTime
Function PauseTimerGameTime(int aiTimerID, bool abPause = true) native protected selfonly

Pause or resume the given game-time timer with aiTimerID

It will attempt to pause if abPause is true or resume if false

If the timer is already in the requested state nothing happens.

### Function: IsBoundGameObjectAvailable
bool Function IsBoundGameObjectAvailable() native

Returns true if this object is attached to an in-game object and that object is available to be operated on. If this returns false then any form, alias, or active magic effect native functions will most likely fail.

### Function: RegisterForActorValueChangedEvent
Function RegisterForActorValueChangedEvent(ObjectReference akObjRef, ActorValue akActorValue) native protected selfonly

Registers to receive an event when an actor value changed for a specified actor and actor value

### Function: RegisterForActorValueGreaterThanEvent
Function RegisterForActorValueGreaterThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly

Registers to receive an event when an actor value is changed for a specified actor and actor value to a value that is greater than the given value

This must be re-registered for every time it is received if the script wants to keep receiving the event

### Function: RegisterForActorValueLessThanEvent
Function RegisterForActorValueLessThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly

Registers to receive an event when an actor value is changed for a specified actor and actor value to a value that is less than the given value

This must be re-registered for every time it is received if the script wants to keep receiving the event

### Function: RegisterForAffinityEvent
Function RegisterForAffinityEvent(AffinityEvent akAffinityEvent) native protected selfonly

Register for the specified affinity event is fired

### Function: RegisterForAnimationEvent
bool Function RegisterForAnimationEvent(ObjectReference akSender, string asEventName) native protected selfonly

Register for the specified animation event from the specified object - returns true if it successfully registered

### Function: RegisterForChallengeEvents
Function RegisterForChallengeEvents() native protected selfonly

Register for challenge events

### Function: RegisterForCustomEvent
Function RegisterForCustomEvent(ScriptObject akSender, CustomEventName asEventName) native protected selfonly


Register for a custom event to be sent from the specified sender. The event will be sent to:

`Event <type>.<event>(<type> akSender, Var[] akParams)`

For example, `MySpecialEvent` on `MyQuest` would be:

`Event MyQuest.MySpecialEvent(MyQuest akSender, Var[] akParams)`

### Function: RegisterForDetectionLOSGain
Function RegisterForDetectionLOSGain(Actor akViewer, ObjectReference akTarget) native protected selfonly

Register for only the first detection-based LOS gain event between the viewer and the target

If the viewer is already looking at the target, an event will be received almost immediately

If the viewer is not the player, the target must be another actor

### Function: RegisterForDetectionLOSLost
Function RegisterForDetectionLOSLost(Actor akViewer, ObjectReference akTarget) native protected selfonly

Register for only the first detection-based LOS lost event between the viewer and the target

If the viewer is already not looking at the target, an event will be received almost immediately

If the viewer is not the player, the target must be another actor

### Function: RegisterForDirectLOSGain
Function RegisterForDirectLOSGain(ObjectReference akViewer, ObjectReference akTarget, string asViewerNode = "", string asTargetNode = "") native protected selfonly

Register for only the first direct LOS gain event between the viewer and the target

If the viewer is already looking at the target, an event will be received almost immediately

### Function: RegisterForDirectLOSLost
Function RegisterForDirectLOSLost(ObjectReference akViewer, ObjectReference akTarget, string asViewerNode = "", string asTargetNode = "") native protected selfonly

Register for only the first direct LOS lost event between the viewer and the target

If the viewer is already not looking at the target, an event will be received almost immediately

### Function: RegisterForDistanceLessThanEvent
Function RegisterForDistanceLessThanEvent(ScriptObject akObj1, ScriptObject akObj2, float afDistance, int aiEventID = 0) native protected selfonly

Register for OnDistanceLessThan when the two objects are less than then afDistance apart. The two objects are interchangeable, and if you register for the two swapped it will simply update the distance. The objects may be reference or reference aliases. use a unique aiEventID to specify multiple events per object. Using the same id for multiple register commands will simply update the distance on the existing event

### Function: RegisterForDistanceGreaterThanEvent
Function RegisterForDistanceGreaterThanEvent(ScriptObject akObj1, ScriptObject akObj2, float afDistance, int aiEventID = 0) native protected selfonly

Register for OnDistanceGreaterThan when the two objects are greater than then afDistance apart. The two objects are interchangeable, and if you register for the two swapped it will simply update the distance. The objects may be reference or reference aliases. use a unique aiEventID to specify multiple events per object. Using the same id for multiple register commands will simply update the distance  on the existing event

### Function: RegisterForHitEvent
Function RegisterForHitEvent(ScriptObject akTarget, ScriptObject akAggressorFilter = None, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) native protected selfonly

Registers for a single hit event. Filters may be exact forms, base objects of references, keywords, factions, reference aliases, ref collection aliases, or form lists containing any or all of them. This also filters any remote hit events that come in.

The power/sneak/bash/block filters are -1 for no filter, 0 (or false) for false only, and 1 (or true) for true only.

Targets can be references, ref aliases, or ref collection aliases

If abMatch is false, then it matches anything that DOESN'T match the filter (NOTs the whole thing).

Objects without registrations CANNOT receive hit events!

### Function: RegisterForHitEventAggressorRefArray
Function RegisterForHitEventAggressorRefArray(ScriptObject akTarget, ObjectReference[] akAggressorFilterRefArray, Form akSourceFilter = None, Form akProjectileFilter = None, \

takes an array for aggressors and calls RegisterForHitEvent for each one as akAgressorFilter

### Function: RegisterForHitEventAggressorFactionArray
Function RegisterForHitEventAggressorFactionArray(ScriptObject akTarget, Faction[] akAggressorFilterFactionArray, Form akSourceFilter = None, Form akProjectileFilter = None, \

takes an array for aggressors and calls RegisterForHitEvent for each one as akAgressorFilter

### Function: RegisterForMagicEffectApplyEvent
Function RegisterForMagicEffectApplyEvent(ScriptObject akTarget, ScriptObject akCasterFilter = None, Form akEffectFilter = None, bool abMatch = true) native protected selfonly

Registers for a single magic effect apply event. Filters may be exact forms, base objects of references, keywords, factions, reference aliases, ref collection aliases, or form lists containing any or all of them. This also filters any remote magic effect apply events that come in.

Targets can be references, ref aliases, or ref collection aliases

If abMatch is false, then it matches anything that DOESN'T match the filter (NOTs the whole thing).

Objects without registrations CANNOT receive magic effect apply events!

### Function: RegisterForMenuOpenCloseEvent
Function RegisterForMenuOpenCloseEvent(string asMenuName) native protected selfonly

Registers this alias to receive events when menus are opened / closed

### Function: RegisterForPlayerSleep
Function RegisterForPlayerSleep() native protected selfonly

Registers this form to receive events when the player sleeps and wakes up

### Function: RegisterForPlayerTeleport
Function RegisterForPlayerTeleport() native protected selfonly

Registers this form to receive events when the player teleports (load door, fast travel, moveto)

### Function: RegisterForPlayerWait
Function RegisterForPlayerWait() native protected selfonly

Registers this form to receive events when the player waits

### Function: RegisterForRadiationDamageEvent
Function RegisterForRadiationDamageEvent(ScriptObject akTarget) native protected selfonly

Registers for a single radiation damage event from the specified target.

Targets can be actors, ref aliases, or ref collection aliases

Objects without registrations CANNOT receive radiation damage events!

### Function: RegisterForRemoteEvent
bool Function RegisterForRemoteEvent(ScriptObject akEventSource, ScriptEventName asEventName) native protected selfonly

Register for the specified event from the specified source. Event must be one sent by the game itself, and not an event defined in ScriptObject. The event will be sent to:

Event <type>.<event>(<type> akSender, <event args>)

For example, OnDeath on an Actor would be:

Event Actor.OnDeath(Actor akSender, Actor akKiller)

But OnDeath on a reference alias would be:

Event ReferenceAlias.OnDeath(ReferenceAlias akSender, Actor akKiller)

Returns true if the registration succeeded

### Function: RegisterForTrackedStatsEvent
Function RegisterForTrackedStatsEvent(string asStat, int aiThreshold) native protected selfonly

Registers this script to receive a single-shot stat event when the stat meets or passes the threshold

If the stat already meets or passes the threshold the event will be sent immediately

### Function: RegisterForStarmapTargetSelectEvent
Function RegisterForStarmapTargetSelectEvent() native protected selfonly

Registers to receive events from Starmap menu

### Function: RegisterForPlanetSiteSelectEvent
Function RegisterForPlanetSiteSelectEvent() native protected selfonly

Registers to receive events from PlanetLandingSiteSelectMenu

### Function: RegisterForTutorialEvent
Function RegisterForTutorialEvent( String asEventName ) native protected selfonly

Registers to receive tutorial-related events

### Function: RegisterForGameplayOptionChangedEvent
Function RegisterForGameplayOptionChangedEvent() native protected selfonly

Registers to receive GameplayOptionChanged events from the settings menu

### Function: RemoveAllInventoryEventFilters
Function RemoveAllInventoryEventFilters() native protected selfonly

Remove all inventory event filters from this effect - it will no longer receive any inventory add/remove events

### Function: RemoveInventoryEventFilter
Function RemoveInventoryEventFilter(Form akFilter) native protected selfonly

Remove an inventory event filter from this object. Item added/removed events matching the specified form (or in the specified form list) will no longer be let through.

Objects without filters CANNOT receive inventory add/remove events!

### Function: SendCustomEvent
Function SendCustomEvent(CustomEventName asEvent, Var[] akArgs = None) native protected selfonly

Sends out a custom event from this object. The custom event must be defined using "CustomEvent <name of event>" somewhere in the script that sends it or its parents

### Function: SetPropertyValue
Function SetPropertyValue(string asPropertyName, Var aValue) native

Sets a property value on this script specified by name. Note that the compiler cannot check that the property exists, nor that the value is the right type. It will also not be able to auto-cast, so you must pre-cast the value to the right type (derived or parent types won't work). Will error if the property is not valid, doesn't exist on the object, is read-only or an auto-property specified as const.

### Function: SetPropertyValueNoWait
Function SetPropertyValueNoWait(string asPropertyName, Var aValue) native

Sets a property value on this script without waiting for it to return. Note that the compiler cannot check that the property exists, nor that the value is the right type. It will also not be able to auto-cast, so you must pre-cast the value to the right type (derived or parent types won't work). Will error if the property is not valid, doesn't exist on the object, is read-only or an auto-property specified as const.

### Function: StartTimer
Function StartTimer(float afInterval, int aiTimerID = 0) native protected selfonly

Start a timer on this script with the specified ID. Interval is in seconds and the timer event will fire only once.

### Function: StartTimerGameTime
Function StartTimerGameTime(float afInterval, int aiTimerID = 0) native protected selfonly

Start a game-time timer on this script with the specified ID. Interval is in hours and the timer event will fire only once.

### Function: UnregisterForActorValueChangedEvent
Function UnregisterForActorValueChangedEvent(ObjectReference akObjRef, ActorValue akActorValue) native protected selfonly

Unregister for the actor value changed event for the specified actor and actor value.

### Function: UnregisterForActorValueGreaterThanEvent
Function UnregisterForActorValueGreaterThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly

Unregister for the actor value greater than event for the specified actor, actor value and comparison value.

### Function: UnregisterForActorValueLessThanEvent
Function UnregisterForActorValueLessThanEvent(ObjectReference akObjRef, ActorValue akActorValue, float afCompareValue) native protected selfonly

Unregister for the actor value greater than event for the specified actor, actor value and comparison value.

### Function: UnregisterForAffinityEvent
Function UnregisterForAffinityEvent(AffinityEvent akAffinityEvent) native protected selfonly

Unregister for an affinity event

### Function: UnregisterForAllActorValueEvents
Function UnregisterForAllActorValueEvents() native protected selfonly

Unregister for all actor value events

### Function: UnregisterForAllAffinityEvents
Function UnregisterForAllAffinityEvents() native protected selfonly

Unregister for all affinity events

### Function: UnregisterForAllEvents
Function UnregisterForAllEvents() native protected selfonly

Remove all event registrations - useful if you're trying to delete something and event registrations are keeping it around

### Function: UnregisterForAllCustomEvents
Function UnregisterForAllCustomEvents() native protected selfonly

Remove all custom event registrations

### Function: UnregisterForAllHitEvents
Function UnregisterForAllHitEvents(ScriptObject akTarget = None) native protected selfonly

Remove all hit event registrations - if target is None - ALL event registrations for this script are removed

### Function: UnregisterForAllMagicEffectApplyEvents
Function UnregisterForAllMagicEffectApplyEvents(ScriptObject akTarget = None) native protected selfonly

Remove all magic effect apply registrations - if target is None - ALL event registrations for this script are removed

### Function: UnregisterForAllMenuOpenCloseEvents
Function UnregisterForAllMenuOpenCloseEvents() native protected selfonly

Remove all menu open/close event registrations

### Function: UnregisterForAllRadiationDamageEvents
Function UnregisterForAllRadiationDamageEvents() native protected selfonly

Remove all radiation damage event registrations

### Function: UnregisterForAllRemoteEvents
Function UnregisterForAllRemoteEvents() native protected selfonly

Remove all remote event registrations

### Function: UnregisterForAllTrackedStatsEvents
Function UnregisterForAllTrackedStatsEvents() native protected selfonly

Remove all tracked stat event registrations

### Function: UnregisterForAnimationEvent
Function UnregisterForAnimationEvent(ObjectReference akSender, string asEventName) native protected selfonly

Unregister for the specified animation event from the specified object

### Function: UnregisterForChallengeEvents
Function UnregisterForChallengeEvents() native protected selfonly

Unregisters this form to receive events when challenges are completed

### Function: UnregisterForCustomEvent
Function UnregisterForCustomEvent(ScriptObject akSender, CustomEventName asEventName) native protected selfonly

Unregister for the specified custom event from the specified object

### Function: UnregisterForDistanceEvents
Function UnregisterForDistanceEvents(ScriptObject akObj1, ScriptObject akObj2, int aiEventID = -1) native protected selfonly

Unregister for any distance events between the two objects (which are interchangable)

specify event id to unregister for a specific event, -1 to unregister for all events matching the two objects

### Function: UnregisterForHitEvent
Function UnregisterForHitEvent(ScriptObject akTarget, ScriptObject akAggressorFilter = None, Form akSourceFilter = None, Form akProjectileFilter = None, int aiPowerFilter = -1, int aiSneakFilter = -1, int aiBashFilter = -1, int aiBlockFilter = -1, bool abMatch = true) native protected selfonly

Unregister for the specified hit event.

### Function: UnregisterForLOS
Function UnregisterForLOS(ObjectReference akViewer, ObjectReference akTarget) native protected selfonly

Unregister for any LOS events between the viewer and target

### Function: UnregisterForMagicEffectApplyEvent
Function UnregisterForMagicEffectApplyEvent(ScriptObject akTarget, ScriptObject akCasterFilter = None, Form akEffectFilter = None, bool abMatch = true) native protected selfonly

Unregister for the specified magic effect apply event.

### Function: UnregisterForMenuOpenCloseEvent
Function UnregisterForMenuOpenCloseEvent(string asMenuName) native protected selfonly

Unregister for the specified menu open/close event

### Function: UnregisterForPlayerSleep
Function UnregisterForPlayerSleep() native protected selfonly

Unregisters this form to receive events when the player sleeps and wakes up

### Function: UnregisterForPlayerTeleport
Function UnregisterForPlayerTeleport() native protected selfonly

Unregisters this form to receive events when the player teleports

### Function: UnregisterForPlayerWait
Function UnregisterForPlayerWait() native protected selfonly

Unregisters this form to receive events when the player waits

### Function: UnregisterForRadiationDamageEvent
Function UnregisterForRadiationDamageEvent(ScriptObject akTarget) native protected selfonly

Unregister for the specified radiation damage event

### Function: UnregisterForRemoteEvent
Function UnregisterForRemoteEvent(ScriptObject akEventSource, ScriptEventName asEventName) native protected selfonly

Unregister this script for the specified event from the specified sender

### Function: UnregisterForTrackedStatsEvent
Function UnregisterForTrackedStatsEvent(string asStat) native protected selfonly

Unregisters this script from receiving an event for the specified stat

### Function: UnregisterForTrackedStatsEventThreshold
Function UnregisterForTrackedStatsEventThreshold(string asStat, int aiThreshold) native protected selfonly

Unregisters this script from receiving an event for the specified stat at the specified threshold

### Function: UnregisterForStarmapTargetSelectEvent
Function UnregisterForStarmapTargetSelectEvent() native protected selfonly

Unregisters from receiving events from Starmap menu

### Function: UnregisterForPlanetSiteSelectEvent
Function UnregisterForPlanetSiteSelectEvent() native protected selfonly

Unregisters from receiving events from PlanetLandingSiteSelectMenu

### Function: UnregisterForTutorialEvent
Function UnregisterForTutorialEvent( String asEventName ) native protected selfonly

Unregisters from receiving tutorial-related events

### Function: UnregisterForGameplayOptionChangedEvent
Function UnregisterForGameplayOptionChangedEvent() native protected selfonly

Unregisters from receiving GameplayOptionChanged events from the settings menu

### Script: ActiveMagicEffect
Scriptname ActiveMagicEffect extends ScriptObject Native Hidden

### Script: Alias
Scriptname Alias extends ScriptObject Native Hidden

#### Script: LocationAlias
Scriptname LocationAlias extends Alias Native Hidden

#### Script: RefCollectionAlias
Scriptname RefCollectionAlias extends Alias Native Hidden

#### Script: ReferenceAlias
Scriptname ReferenceAlias extends Alias Native Hidden

### Script: Form
Scriptname Form extends ScriptObject Native Hidden

#### Script: Action
Scriptname Action extends Form Native Hidden

#### Script: Activator
Scriptname Activator extends Form Native Hidden

##### Function: IsRadio
bool Function IsRadio() Native

Returns whether this activator is a radio or not

##### Script: Flora
Scriptname Flora extends Activator Native Hidden

##### Script: Furniture
Scriptname Furniture extends Activator Native Hidden

###### Function: GetAssociatedForm
Form Function GetAssociatedForm() native

Get the associated form for this furniture

##### Script: TalkingActivator
Scriptname TalkingActivator extends Activator Native Hidden

#### Script: ActorBase
Scriptname ActorBase extends Form Native Hidden

#### Script: ActorValue
Scriptname ActorValue extends Form Native Hidden

#### Script: AffinityEvent
Scriptname AffinityEvent extends Form Native Hidden

#### Script: Ammo
Scriptname Ammo extends Form Native Hidden

#### Script: Armor
Scriptname Armor extends Form Native Hidden

#### Script: AssociationType
Scriptname AssociationType extends Form Native Hidden

#### Script: Book
Scriptname Book Extends Form Native Hidden

#### Script: CameraShot
Scriptname CameraShot extends Form Native Hidden

#### Script: Cell
Scriptname Cell extends Form Native Hidden

#### Script: Challenge
Scriptname Challenge extends Form native hidden

#### Script: Class
Scriptname Class extends Form Native Hidden

#### Script: CombatStyle
Scriptname CombatStyle extends Form Native Hidden

#### Script: ConditionForm
Scriptname ConditionForm extends Form Native Hidden

#### Script: Container
Scriptname Container extends Form Native Hidden

#### Script: Curve
Scriptname Curve extends Form Native Hidden

#### Script: Door
Scriptname Door extends Form Native Hidden

#### Script: EffectShader
Scriptname EffectShader extends Form Native Hidden

#### Script: Enchantment
Scriptname Enchantment extends Form Native Hidden

#### Script: Explosion
Scriptname Explosion extends Form Native Hidden

#### Script: Faction
Scriptname Faction extends Form Native Hidden

#### Script: FormList
Scriptname FormList extends Form Native Hidden

#### Script: GameplayOption
Scriptname GameplayOption extends Form Native Hidden

#### Script: GlobalVariable
Scriptname GlobalVariable extends Form Native Hidden

#### Script: Hazard
Scriptname Hazard extends Form Native Hidden

#### Script: HeadPart
Scriptname HeadPart Extends Form Native Hidden

#### Script: Idle
Scriptname Idle extends Form Native Hidden

#### Script: IdleMarker
Scriptname IdleMarker extends Form Native Hidden

#### Script: ImageSpaceModifier
Scriptname ImageSpaceModifier extends Form Native Hidden

#### Script: ImpactDataSet
Scriptname ImpactDataSet extends Form Native Hidden

#### Script: Ingredient
Scriptname Ingredient extends Form Native Hidden

#### Script: InstanceNamingRules
Scriptname InstanceNamingRules extends Form Native Hidden

#### Script: Keyword
Scriptname Keyword Extends Form Native Hidden

##### Script: LocationRefType
Scriptname LocationRefType extends Keyword Native Hidden

#### Script: LegendaryItem
Scriptname LegendaryItem extends Form native hidden

#### Script: LeveledActor
Scriptname LeveledActor extends Form Native Hidden

#### Script: LeveledItem
Scriptname LeveledItem extends Form Native Hidden

#### Script: LeveledSpaceshipBase
Scriptname LeveledSpaceshipBase extends Form Native Hidden

#### Script: LeveledSpell
Scriptname LeveledSpell extends Form Native Hidden

#### Script: Light
Scriptname Light extends Form Native Hidden

#### Script: Location
Scriptname Location extends Form Native Hidden

#### Script: MagicEffect
Scriptname MagicEffect extends Form Native Hidden

#### Script: Message
Scriptname Message extends Form Native Hidden

#### Script: MiscObject
Scriptname MiscObject extends Form Native Hidden

##### Script: ConstructibleObject
Scriptname ConstructibleObject extends MiscObject Native Hidden

##### Script: Key
Scriptname Key extends MiscObject Native Hidden

##### Script: SoulGem
Scriptname SoulGem extends MiscObject Native Hidden

#### Script: MusicType
Scriptname MusicType extends Form Native Hidden

#### Script: Note
Scriptname Note Extends Form Native Hidden

#### Script: ObjectMod
Scriptname ObjectMod extends Form Native Hidden

#### Script: ObjectReference
Scriptname ObjectReference extends Form Native Hidden

##### Script: Actor
Scriptname Actor extends ObjectReference Native Hidden

##### Script: SpaceshipReference
Scriptname SpaceshipReference extends ObjectReference Native Hidden

#### Script: Outfit
Scriptname Outfit extends Form Native Hidden

#### Script: Package
Scriptname Package extends Form Native Hidden

#### Script: PackIn
Scriptname PackIn extends Form Native Hidden

#### Script: Perk
Scriptname Perk extends Form Native Hidden

#### Script: Planet
Scriptname Planet extends Form Native Hidden

#### Script: Potion
Scriptname Potion extends Form Native Hidden

#### Script: Projectile
Scriptname Projectile extends Form Native Hidden

#### Script: Quest
Scriptname Quest extends Form Native Hidden

#### Script: Race
Scriptname Race extends Form Native Hidden

#### Script: ResearchProject
Scriptname ResearchProject extends Form Native Hidden

#### Script: Resource
Scriptname Resource extends Form Native Hidden

#### Script: Scene
Scriptname Scene extends Form Native Hidden

#### Script: Scroll
Scriptname Scroll extends Form Native Hidden

#### Script: ShaderParticleGeometry
Scriptname ShaderParticleGeometry extends Form Native Hidden

#### Script: Shout
Scriptname Shout extends Form Native Hidden

#### Script: SpaceshipBase
Scriptname SpaceshipBase Extends Form Native Hidden

#### Script: SpeechChallengeObject
Scriptname SpeechChallengeObject extends Form Native Hidden

#### Script: Spell
Scriptname Spell extends Form Native Hidden

#### Script: Static
Scriptname Static Extends Form Native Hidden

##### Script: MovableStatic
Scriptname MovableStatic Extends Static Native Hidden

#### Script: Terminal
Scriptname Terminal extends Form Native Hidden

#### Script: TerminalMenu
Scriptname TerminalMenu extends Form Native Hidden

#### Script: TextureSet
Scriptname TextureSet extends Form Hidden Native

#### Script: Topic
Scriptname Topic extends Form Native Hidden

#### Script: TopicInfo
Scriptname TopicInfo extends Form Native Hidden

#### Script: VisualEffect
Scriptname VisualEffect extends Form Native Hidden

#### Script: VoiceType
Scriptname VoiceType extends Form Native Hidden

#### Script: Weapon
Scriptname Weapon extends Form Native Hidden

#### Script: Weather
Scriptname Weather extends Form Native Hidden

#### Script: WordOfPower
Scriptname WordOfPower Extends Form Native Hidden

#### Script: WorldSpace
Scriptname WorldSpace extends Form Native Hidden

#### Script: WwiseEvent
Scriptname WwiseEvent extends Form Native Hidden

### Script: InputEnableLayer
Scriptname InputEnableLayer extends ScriptObject Native Hidden

## Script: Utility
Scriptname Utility Native Hidden

### Function: CallGlobalFunction
Var Function CallGlobalFunction(string asScriptName, string asFuncName, Var[] aParams) native global

Calls a global function specified by name. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function or script type are not valid or don't exist

### Function: CallGlobalFunctionNoWait
Function CallGlobalFunctionNoWait(string asScriptName, string asFuncName, Var[] aParams) native global

Calls a global function specified by name without waiting for it to return. Note that the compiler cannot check that the function exists, nor that the parameters are the right type. It will also not be able to auto-cast, so you must pre-cast the parameters to the right type (derived or parent types won't work). Will error if the function or script type are not valid or don't exist

### Function: GameTimeToString
string Function GameTimeToString(float afGameTime) native global

Converts a float game time (in terms of game days passed) to a string detailing the date and time it represents in "MM/DD/YYYY HH:MM" format. A 24-hour clock is used, and the function is latent (due to issues in the current architecture with returning strings from code)

### Function: GetCurrentGameTime
float Function GetCurrentGameTime() native global

Obtains the current game time in terms of game days passed (same as the global variable)

### Function: GetCurrentRealTime
float Function GetCurrentRealTime() native global

Obtains the number of seconds since the application started (the same timer that WaitMenuPause uses)

Does not take into account menu-paused, or VM frozen time

Most useful for determining how long something took to run

### Function: GetCurrentStackID
int Function GetCurrentStackID() native global debugOnly

Obtains the ID number of the current running stack

### Function: IntToHex
String Function IntToHex(int IntID) global native

Int to Hex converter. General use, but mainly for converting GetFormID which returns an Int to get the Hex ID

### Function: IsGameMenuPaused
bool Function IsGameMenuPaused() native global

Returns whether the game is currently in menu-paused or not

### Function: RandomFloat
float Function RandomFloat(float afMin = 0.0, float afMax = 1.0) native global

Generates a random floating point number between afMin and afMax (inclusive)

### Function: RandomFloatsFromSeed
float[] Function RandomFloatsFromSeed(int aiSeed, int aiCount, float afMin = 0.0, float afMax = 1.0) native global

Generates an array of pseudorandom floating point numbers from a specific seed between afMin and afMax (inclusive)

### Function: RandomInt
int Function RandomInt(int aiMin = 0, int aiMax = 100) native global

Generates a random integer between aiMin and aiMax (inclusive)

### Function: RandomIntsFromSeed
int[] Function RandomIntsFromSeed(int aiSeed, int aiCount, int aiMin = 0, int aiMax = 100) native global

Generates an array of pseudorandom integer numbers from a specific seed between aiMin and aiMax (inclusive)

### Function: SetINIFloat
function SetINIFloat(string ini, float value) native global debugOnly

Set the given INI by type

### Function: SetINIInt
function SetINIInt(string ini, int value) native global debugOnly

Set the given INI by type

### Function: SetINIBool
function SetINIBool(string ini, bool value) native global debugOnly

Set the given INI by type

### Function: SetINIString
function SetINIString(string ini, string value) native global debugOnly

Set the given INI by type

### Function: SplitStringChars
int[] Function SplitStringChars(string aString) native global

String parsing functions

### Function: Wait
Function Wait(float afSeconds) native global

Waits for the specified amount of time (latent). Timer will not run during menu mode

### Function: WaitGameTime
Function WaitGameTime(float afHours) native global

Waits for the specified amount of game time (latent)

### Function: WaitMenuPause
Function WaitMenuPause(float afSeconds) native global

Waits for the specified amount of time (latent) - Timer WILL run during menu mode

Frame rate capture function - only available in beta version

### Function: CaptureFrameRate
string Function CaptureFrameRate(int numFrames) native global debugOnly

Frame rate capture function - only available in beta version

Gets you a string describing the frame rate for a certain number of frames

(String will be no longer than 1K characters long, separated by commas)

### Function: EnterTestData
Function EnterTestData(string astestType, string astestMatter, string astestDetails, string astestResultContext, string astestResult) native global debugOnly

Frame rate capture function - only available in beta version

Sends the passed in test data to the tests website.

### Function: PostStartUpTimes
Function PostStartUpTimes() native global debugOnly

Sends the start up times to the tests website.

Frame rate capture function - only available in beta version

### Function: StartFrameRateCapture
Function StartFrameRateCapture() native global debugOnly

Starts or ends a frame rate capture -- then you can get the min or max since frame capture started at any time

Frame rate capture function - only available in beta version

### Function: EndFrameRateCapture
Function EndFrameRateCapture() native global debugOnly

Starts or ends a frame rate capture -- then you can get the min or max since frame capture started at any time

Frame rate capture function - only available in beta version

### Function: GetAverageFrameRate
float Function GetAverageFrameRate() native global debugOnly

Frame rate capture function - only available in beta version

### Function: GetMinFrameRate
float Function GetMinFrameRate() native global debugOnly

Frame rate capture function - only available in beta version

### Function: GetMaxFrameRate
float Function GetMaxFrameRate() native global debugOnly

Frame rate capture function - only available in beta version

### Function: GetCurrentMemory
string Function GetCurrentMemory() native global debugOnly

Must be called first, it sets up the memory stats used by the other functions

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetCount
int Function GetBudgetCount() native global debugOnly

Memory tracking function - only available if memory tracking is turned on

### Function: GetCurrentBudget
string Function GetCurrentBudget(int aiBudgetNumber) native global debugOnly

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetLimit
string Function GetBudgetLimit(int aiBudgetNumber) native global debugOnly

Memory tracking function - only available if memory tracking is turned on

### Function: OverBudget
bool Function OverBudget(int aiBudgetNumber) native global debugOnly

Memory tracking function - only available if memory tracking is turned on

### Function: GetBudgetName
string Function GetBudgetName(int aiBudgetNumber) native global debugOnly

Memory tracking function - only available if memory tracking is turned on

### Function: ExpiryDay
float Function ExpiryDay(float DaysFromNow, Planet LocalPlanet = none, float MaxUniversalDays = -1.0, float FutureStartDay = -1.0) global

returns a float representing days in the future from now (in terms of GameDaysPassed - where 1 = 24 hours)

**DaysFromNow**: how many days in the future should the expiration date be?

**LocalPlanet**: (optional, ignored if none) will scale DaysFromNow so that it will reflect local day length on planet is if different than universal 24 standard

**MaxUniversalDays**: (optional, ignored if <= 0) - no matter the local day length scale, this is the max (24 hour) days you want to add - useful for tidally locked planets, or planets with exceptionally long days

**FutureStartDay**: (optional, ignored if < GameDaysPassed) - the start day to add DaysFromNow to.

### Function: HasExpiryDayPassed
bool Function HasExpiryDayPassed(float afExpiryDay) global

checks to see if the passed in value is less than the current day

### Function: GetHoursUntilLocalHour
float Function GetHoursUntilLocalHour(float afTargetHourLocal) global

returns hours until specified LOCAL target hour (local equivalent of 24-hour time, 0.0-24.0)

### Function: GetFirstPlayer
ObjectReference Function GetFirstPlayer(ObjectReference refToCheck01, ObjectReference refToCheck02, ObjectReference refToCheck03 = NONE, ObjectReference refTocheck04 = NONE) global

returns first player in list of refs passed in (mainly for use in distance check events)

### Function: GetFirstNonPlayer
ObjectReference Function GetFirstNonPlayer(ObjectReference refToCheck01, ObjectReference refToCheck02, ObjectReference refToCheck03 = NONE, ObjectReference refTocheck04 = NONE) global

returns first non-player in list of refs passed in (mainly for use in distance check events)
