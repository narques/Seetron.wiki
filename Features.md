## 1. GenericCB
Object: LXSmartObject
Methods: RegisterCB, UnregisterCB, InvokeCB
Purpose: Allow the developer to create named callback between LXSmartObject.

## 2. PredefinedCB
Object: LXSmartObject
Methods: RegisterCB_OnPropertyChanged, UnregisterCB_OnPropertyChanged, RegisterCB_OnPropertiesChanged, UnregisterCB_OnPropertiesChanged
Purpose: Callback when a property is changed.
Usage: LXController + LXPropertyView

## 3. Observable/Observer
Objects: LXObservable and LXObserver derived 
Methods: 
Purpose: Allow a object to register 
Usage: CommandManager (Observable) 
Pros: Register a full object as observer.
Cons: The Observer receives all the Observable events.

## 4. LXEventManager
Object: LXActor
Methods: RegisterEvent with the Corresponding LXActor methods
Purpose: Allow a LXActor to register itself to the system events. Today Mouse and keyboard inputs
Usage: LXActorMeshGizmo noticed by a selection change.
Pros: Event granularity, Instance granularity

 