Welcome to the PluginManager wiki!

# Introduction

The Plug-in architecture is composed of a set of Core APIs and many loadable modules providing additional features or services to an application, referred to as plug-ins.

This level of modularity has a number of benefits:

* Easier parallel feature development
* The ability to mix and match features 
* Enable unit testing at module level
* Speed-up prototyping and foster code re-use

# Concepts

A plug-in is simply a code library that...
 
 is linked/loaded at run-time. 
 exposes one or more C++ interfaces. We call them Extensions 
 requires zero or more C++ interfaces from other plug-ins. we call them Dependencies 

![diagram](https://www.lucidchart.com/publicSegments/view/55030e9f-72e8-4fb3-8d88-02e20a00db37/image.png)

Plug-ins generally provide some kind of service, feature or function. They often depend on other interfaces. Implementation of those interfaces are provided by other plug-ins.

# Architecture

The Plugin Manager loads all plugins (shared libraries) and connect the Extensions with the Dependencies.
The list of plugin to be loaded is provided by a configuration file (.json file)

![Plugin Manager class diagram](https://www.lucidchart.com/publicSegments/view/55030f99-7194-4b28-b211-636a0a00db37/image.png)

# How To

## Defining your Interface

Your interface must inherit from IPluginInterface and provide the following implementation for the id() and rttiMatch() method.
The use of the Qt Macro [Q_DECLARE_INTERFACE](http://doc.qt.io/qt-5/qtplugin.html#Q_DECLARE_INTERFACE) is required by [QPluginLoader](http://doc.qt.io/qt-5/qpluginloader.html) class, in charge of loading the dynamic library.

***

`> > class IGeneratorManager: public IPluginInterface`
`> > {`
`> > public:`
`> >     virtual ~IGeneratorManager() {}`

`> >     virtual QWidget* widget() = 0;`

`> >     virtual InterfaceId id() const`
`> >     {`
`> >         return InterfaceId("IGeneratorManager");`
`> >     }`

`> >     virtual bool rttiMatch(const char *str) const`
`> >     {`
`> >       return (::strcmp(id().name().c_str(), str) == 0);`
`> >     }`
`> > };`

`> > }`
`> > }`

`> > Q_DECLARE_INTERFACE(plugin::interfaces::IGeneratorManager, "IGeneratorManager")`

***

The Plugin itself must inherit IPluginLib as follow:

***

class NumberGeneratorPlugin : public QObject,  public plugin::StdPluginLib
{
    Q_OBJECT
    Q_PLUGIN_METADATA(IID "IPluginLib")
    Q_INTERFACES(plugin::interfaces::IPluginLib)
public:
    NumberGeneratorPlugin();
    ~NumberGeneratorPlugin();

    virtual void connectExtension(QSharedPointer<plugin::interfaces::IPluginInterface> iface);

private:
    QSharedPointer<NumberGeneratorImpl> _numberGen;
};

***

_Note: It must also inherit QObject. I will try to move this dependency up the tree in order to simplify the plugin creation._