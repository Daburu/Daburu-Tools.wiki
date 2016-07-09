[//]: # (Reference Links)
[Link to List of Actions]: https://github.com/Daburu/Daburu-Tools/wiki/API-%28DaburuTools.Action%29#listofactions

List of all Miscellaneous Actions. For full list of actions, please visit [here][Link to List of Actions]

###Miscellaneous Actions
---
<br/>
####<a name="volumetoaction">VolumeToAction</a>

**_Description_**  
VolumeToAction changes an AudioSource component from the current volume to the specified volume, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public VolumeToAction(AudioSource _audioSource, Graph _graph, float _desiredVolume, float _actionDuration)`  
Creates a `VolumeToAction` with a specified Graph for the change in volume.

`public VolumeToAction(AudioSource _audioSource, float _desiredVolume, float _actionDuration)`  
Creates a `VolumeToAction` defaulted to Graph.Linear for the change in volume.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the volume change will adhere to.

`public void SetDesiredVolume(float _newDesiredVolume)`  
Can re-define the desired target volume of the `VolumeToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `VolumeToAction`.

**_Example_**
```csharp
VolumeToAction volUp = new VolumeToAction(gameObject.GetComponent<AudioSource>(), 1.0f, 5.0f);
volUp.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(volUp);
```
[Back to List of Actions][Link to List of Actions]

---
<br/>
####<a name="imagealphatoaction">ImageAlphaToAction</a>

**_Description_**  
ImageAlphaToAction changes the current alpha of an Image component to the specified alpha, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public ImageAlphaToAction(Image _image, Graph _graph, float _desiredAlpha, float _actionDuration)`  
Creates an `ImageAlphaToAction` with a specified Graph for the change in alpha.

`public ImageAlphaToAction(Image _image, float _desiredAlpha, float _actionDuration)`  
Creates an `ImageAlphaToAction` defaulted to Graph.Linear for the change in alpha.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the alpha change will adhere to.

`public void SetDesiredAlpha(float _newDesiredAlpha)`  
Can re-define the desired desired alpha of the `ImageToAlphaAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `ImageToAlphaAction`.

**_Example_**
```csharp
ImageToAlphaAction fadeAway = new ImageAlphaToAction(gameObject.GetComponent<Image>(), 0.0f, 2.0f);
fadeAway.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(fadeAway);
```
[Back to List of Actions][Link to List of Actions]

---
<br/>
####<a name="rawimagealphatoaction">RawImageAlphaToAction</a>

**_Description_**  
RawImageAlphaToAction changes the current alpha of a RawImage component to the specified alpha, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public RawImageAlphaToAction(RawImage _rawImage, Graph _graph, float _desiredAlpha, float _actionDuration)`  
Creates a `RawImageAlphaToAction` with a specified Graph for the change in alpha.

`public RawImageAlphaToAction(RawImage _rawImage, float _desiredAlpha, float _actionDuration)`  
Creates a `RawImageAlphaToAction` defaulted to Graph.Linear for the change in alpha.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the alpha change will adhere to.

`public void SetDesiredAlpha(float _newDesiredAlpha)`  
Can re-define the desired desired alpha of the `RawImageAlphaToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `RawImageAlphaToAction`.

**_Example_**
```csharp
RawImageAlphaToAction fadeAway = new RawImageAlphaToAction(gameObject.GetComponent<RawImage>(), 0.0f, 2.0f);
fadeAway.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(fadeAway);
```
[Back to List of Actions][Link to List of Actions]

---
<br/>
####<a name="textalphatoaction">TextAlphaToAction</a>

**_Description_**  
TextAlphaToAction changes the current alpha of a Text component to the specified alpha, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public TextAlphaToAction(Text _text, Graph _graph, float _desiredAlpha, float _actionDuration)`  
Creates a `TextAlphaToAction` with a specified Graph for the change in alpha.

`public TextAlphaToAction(Text _text, float _desiredAlpha, float _actionDuration)`  
Creates a `TextAlphaToAction` defaulted to Graph.Linear for the change in alpha.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the alpha change will adhere to.

`public void SetDesiredAlpha(float _newDesiredAlpha)`  
Can re-define the desired desired alpha of the `TextAlphaToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `TextAlphaToAction`.

**_Example_**
```csharp
TextAlphaToAction fadeAway = new TextAlphaToAction(gameObject.GetComponent<Text>(), 0.0f, 2.0f);
fadeAway.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(fadeAway);
```
[Back to List of Actions][Link to List of Actions]

---
<br/>
####<a name="canvasgroupalphatoaction">CanvasGroupAlphaToAction</a>

**_Description_**  
CanvasGroupAlphaToAction changes the current alpha of a CanvasGroup component to the specified alpha, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public CanvasGroupAlphaToAction(CanvasGroup _canvasGroup, Graph _graph, float _desiredAlpha, float _actionDuration)`  
Creates a `CanvasGroupAlphaToAction` with a specified Graph for the change in alpha.

`public CanvasGroupAlphaToAction(CanvasGroup _canvasGroup, float _desiredAlpha, float _actionDuration)`  
Creates a `CanvasGroupAlphaToAction` defaulted to Graph.Linear for the change in alpha.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the alpha change will adhere to.

`public void SetDesiredAlpha(float _newDesiredAlpha)`  
Can re-define the desired desired alpha of the `CanvasGroupAlphaToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `CanvasGroupAlphaToAction`.

**_Example_**
```csharp
CanvasGroupAlphaToAction fadeAway = new CanvasGroupAlphaToAction(gameObject.GetComponent<CanvasGroup>(), 0.0f, 2.0f);
fadeAway.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(fadeAway);
```
[Back to List of Actions][Link to List of Actions]

---
<br/>
####<a name="spriterendereralphatoaction">SpriteRendererAlphaToAction</a>

**_Description_**  
SpriteRendererAlphaToAction changes the current alpha of a SpriteRenderer component to the specified alpha, over the specified span of time, following a specified Graph (if any).

**_Constructors_**  
`public SpriteRendererAlphaToAction(SpriteRenderer _spriteRenderer, Graph _graph, float _desiredAlpha, float _actionDuration)`  
Creates a `SpriteRendererAlphaToAction` with a specified Graph for the change in alpha.

`public SpriteRendererAlphaToAction(SpriteRenderer _spriteRenderer, float _desiredAlpha, float _actionDuration)`  
Creates a `SpriteRendererAlphaToAction` defaulted to Graph.Linear for the change in alpha.

**_Public Functions_**  
`public void SetGraph(Graph _newGraph)`  
Can set the desired Graph for which the alpha change will adhere to.

`public void SetDesiredAlpha(float _newDesiredAlpha)`  
Can re-define the desired desired alpha of the `SpriteRendererAlphaToAction`.

`public void SetActionDuration(float _newActionDuration)`  
Can re-define the desired action duration of the `SpriteRendererAlphaToAction`.

**_Example_**
```csharp
SpriteRendererAlphaToAction fadeAway = new SpriteRendererAlphaToAction(gameObject.GetComponent<SpriteRenderer>(), 0.0f, 2.0f);
fadeAway.SetGraph(Graph.InverseExponential);
ActionHandler.RunAction(fadeAway);
```
[Back to List of Actions][Link to List of Actions]

---