# Introduction

Dependency injection (DI) is a general concept for object oriented programming.

If you are new to the topic, then I recommend you [this introduction](https://www.codementor.io/@copperstarconsulting/dependency-injection-a-gentle-introduction-697qjipog).
You might also be interested in the [introduction from the Zenject library](https://github.com/modesttree/Zenject#theory), which is another DI library for C#.
If you are interested in a bit of history on DI and the approach taken by other (Java) libs then I recommend you the first minutes of [this talk](https://www.youtube.com/watch?v=oK_XtfXPkqw) from Google Developers on YouTube. The talk covers a bit of Spring and XML bean definitions, Google Guice (UniInject and Zenject are similar to Guice), and Dagger 2.

# UniInject

Anyway, the DI library used in UltraStar Play is called **UniInject**. The following are its **key features**:

- Field, property, method and constructor injection
- cyclic dependencies are handled, except for constructor injection
- scene injection is finished after the Awake() method, such that the injected values can be used in the Start() and OnEnable() methods for setup logic
- optional injection
- custom key for injection (the default is the type of the field that should be injected)
- using GetComponent, GetComponentInChildren, etc. as alternative search methods to find values to be injected
- to facilitate testing, the values of GetComponent, GetComponentInChildren, etc. are mockable. Thus, for tests the scene hierarchy can be simulated.
- manual injection of fields using the inspector can be checked via the [InjectedInInspector] annotation

## SceneInjectionManager

The SceneInjectionManager is one of our CommonSceneObjects. It is taking care of finding IBinder instances in the scene and injecting the bound objects into all scripts that implement the INeedInjection interface. This is done in Awake(), such that injection is complete when the Start() method is entered:

- SceneInjectionManager.Awake()
    - Analyze the scene to find binders, scripts that need injection, and listeners
    - Create bindings
    - Perform injection
    - Notify listeners

Note that injection of the scene is done after binding. Thus, an IBinder cannot use injected fields to create new bindings.
```
public class MyCoolSceneController : MonoBehaviour, IBinder
{
    [Inject]
    private SettingsManager settingsManager;
    
    public List<IBinding> GetBindings()
    {
        BindingBuilder bb = new BindingBuilder();
        // The following will not work, because settingsManager has not yet been injected
        // when GetBindings() is called by the SceneInjectionManager.
        bb.BindExistingInstance(settingsManager.Settings);
        return bb.GetBindings();
    }
}
```

### ISceneInjectionFinishedListener / OnSceneInjectionFinished

After injection of the scene is complete, the SceneInjectionManager notifies all instances of ISceneInjectionFinishedListener.
This will be done before any Start() method is called by Unity.

## Get an instance that has been bound

```
...
using UniInject;

public class MyCoolScript2 : INeedInjection
{
    [Inject]
    private SceneNavigator sceneNavigator;

    [Inject(optional = true)]
    private MyCoolButOptionalScript myCoolButOptionalScript;

    [Inject(key = "myCustomKey")]
    private int foo;

    [Inject(searchMethod = SearchMethods.GetComponent)]
    private RectTransform rectTransform;

    void Start() {
        // Do something with the injected instances.
    }
}
```

## Binding an instance

```
...
using UniInject;

public class MyCoolSceneController : MonoBehaviour, IBinder
{
    [InjectedInInspector]
    public SongAudioPlayer songAudioPlayer;
    
    public List<IBinding> GetBindings()
    {
        BindingBuilder bb = new BindingBuilder();
        bb.BindExistingInstance(songAudioPlayer);
        bb.BindExistingInstance(this);
        return bb.GetBindings();
    }
}
```

The CommonSceneObjectsBinder is another good example of how instances are bound.

## Inject scripts that are created at runtime

```
...
using UniInject;

public class MyCoolScriptThatInstantiatesAnotherScript : MonoBehaviour
{
    [InjectedInInspector]
    public AnotherScript anotherScriptPrefab;

    // The SceneInjectionManager is binding the SceneInjector itself.
    [Inject]
    private Injector injector;
    
    public void InstantiateSomeOtherMonoBehaviour()
    {
        // this.transform will be the parent transform of the newly created instance.
        AnotherScript anotherScript = Instantiate(anotherScriptPrefab, this.transform);
        injector.Inject(anotherScript);
    }
}
```

## Verify Scene

The Menu Item **UniInject > Check current scene** will perform the following checks:

- There is a binding for every value that should be injected
- Fields marked with [InjectedInInspector] actually have a value

## Digging deeper

The tests for UniInject are a good way to get an idea what can and cannot be done using UniInject.