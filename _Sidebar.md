## Introduction

- [[Introduction|Introduction]]
- What is Dependency Injection?
  - [[Theory|Theory]]
  - [[Misconceptions|Misconceptions]]
- [[FAQ|FAQ]]

## Core

- Register Bindings to the DI Container (rework this section maybe split it into segments)
  - [[Intro|Intro]]
  - [[Injection|Injection]]
  - [[Scene Hierarchy Bindings|Scene Hierarchy Bindings]]
  - [Construction Methods](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Construction-Methods)
- Using Non-MonoBehaviour Classes
  - [[ITickable|ITickable]]
  - [[IInitializable|IInitializable]]
  - [[IDisposable|IDisposable]]
  - [[BindInterfacesTo and BindInterfacesAndSelfTo|BindInterfacesTo and BindInterfacesAndSelfTo]]
  - [[Update and Initialization Order|Update and Initialization Order]]
- [Object Graph Validation](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Object-Graph-Validation)
- [[General Guidelines Recommendations Gotchas Tips and Tricks|General Guidelines, Recommendations, Gotchas, Tips and Tricks]]
- [[Cheatsheet|Cheatsheet]]

## Intermediate
> Things that you may not need immediately, but likely very soon (especially factories as those are needed to instantiate objects in runtime while having their dependencies properly injected).

- Factories
  - [[Creating Objects Dynamically|Creating Objects Dynamically]]
  - [Sub-Containers And Factory-Facades](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Sub-Containers-And-Factory-Facades)
  - [[ZenAutoInjecter|ZenAutoInjecter]]
- Scene Loading & Zenject
  - [[Injecting data across scenes|Injecting data across scenes]]
  - [[Multi Scene Editing in Zenject aka. Scene Parenting Using Contract Names|Multi Scene Editing in Zenject aka. Scene Parenting Using Contract Names]]
  - [[Default Scene Parents|Default Scene Parents]]
  - [[Scene Decorators|Scene Decorators]]

## Advanced

- Binding
  - [Game Object Bind Methods](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Game-Object-Bind-Methods)
  - [Optional Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Optional-Binding)
  - [Conditional Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Conditional-Bindings)
  - [List Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/List-Binding)
  - [Global Binding aka. Project Context](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Global-Binding-aka.-Project-Context)
  - [Identifiers](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Identifiers)
  - [Non-Generic Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Non-Generic-Binding)
  - [Convention-Based Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Convention-Based-Binding)
  - [Decorator Binding](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Decorator-Binding)
- Installers
  - [Scriptable Object Installer](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Scriptable-Object-Installer)
  - [Runtime Parameters For Installers](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Runtime-Parameters-For-Installers)
  - [Composite Installers](https://github.com/mariaheine/Zenject-But-Wiki/wiki/Composite-Installers)

## Additions
- [[Philosophy Of Zenject|Philosophy Of Zenject]]