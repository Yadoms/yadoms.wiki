Here are exposed the main principles to write the code of your plugin. In example below, we suppose that the created plugin name is `MyPlugin`.

Your plugin will take place in a library. Yadoms will load dynamically this library. To make Yadoms recognize your plugin, you have to provide 2 elements :
* A class implementing the IPlugin interface, which does the main plugin job.
* A static exported function `construct`, which aims to create an instance of your class

# Recommended file structure
Plugin is generally composed by these files (at least !) :
* MyPlugin.h : declaration of the class (CMyPlugin) implementing the IPlugin interface
* MyPlugin.cpp : definition of CMyPlugin. Also declare the exported `construct` method
* MyPluginConfiguration.h : declaration of the configuration getter class (CMyPluginConfiguration)
* MyPluginConfiguration.cpp : definition of CMyPluginConfiguration

# Namespace
We recommend to use an alias for the plugin API namespace (as in the reste of this example), adding this line in yout MyPlugin.h file :

    // Shortcut to yPluginApi namespace
    namespace yApi = shared::plugin::yPluginApi;

In the rest of your code, you can then access to a function/object of the yPluginApi like : `yApi::IDeviceCommand`

# The construct function
This function gives Yadoms the mean to instantiate your main class.
A macro helper is provided to declare this function. In MyPlugin.cpp, simply call this macro like :

    #include <shared/plugin/ImplementationHelper.h>
    IMPLEMENT_PLUGIN(CMyPlugin)

# The main class CMyPlugin
This class manage all your plugin. It must implement IPlugin (note that IPlugin is in shared::plugin namespace), like :

    #pragma once
    #include <shared/plugin/IPlugin.h>
    #include "MyPluginConfiguration.h"

    class CMyPlugin: public shared::plugin::IPlugin
    {
    public:
       //--------------------------------------------------------------
       /// \brief	Constructor
       //--------------------------------------------------------------
       CMyPlugin();

       //--------------------------------------------------------------
       /// \brief	Destructor
       //--------------------------------------------------------------
       virtual ~CMyPlugin();

       // IPlugin implementation
       virtual void doWork(boost::shared_ptr<yApi::IYPluginApi> context);
      // [END] IPlugin implementation

    private:
       //--------------------------------------------------------------
       /// \brief	The plugin configuration
       //--------------------------------------------------------------
       CMyPluginConfiguration m_configuration;
    };

Note that this class do only 2 things :
* Implement doWork function : all your working code will be here. This method is called by Yadoms when plugin instance starts.
* Store the plugin configuration

## doWork function
The dowork function contains mainly a loop (almost infinite). This function receive an instanciation of the IYPluginApi (`context`). This object allows your plugin to interact with Yadoms.
Your plugin will receive commands from Yadoms by the event handler (`context->getEventHandler()`). This object enables to wait for a Yadoms command without CPU load.
The example for MyPlugin.cpp file, containing a simple doWork function :

    #include "stdafx.h"
    #include "MyPlugin.h"
    #include <shared/plugin/ImplementationHelper.h>
    
    // Use this macro to define all necessary to make your library a Yadoms valid plugin.
    // Note that you have to provide some extra files, like package.json, and icon.png
    IMPLEMENT_PLUGIN(CMyPlugin)
    
    CMyPlugin::CMyPlugin()
    {
    }
    
    CMyPlugin::~CMyPlugin()
    {
    }

    void CMyPlugin::doWork(boost::shared_ptr<yApi::IYPluginApi> context)
    {
       try
       {
          YADOMS_LOG(debug) << "CMyPlugin is starting...";
    
          // Load configuration values (provided by database)
          m_configuration.initializeWith(context->getConfiguration());
    
          // Informs Yadoms about the plugin actual state
          context->setPluginState(yApi::historization::EPluginState::kRunning);
    
          // the main loop
          while (1)
          {
             // Wait for an event
             switch(context->getEventHandler().waitForEvents())
             {
             case yApi::IYPluginApi::kEventDeviceCommand:
                {
                   // A command was received from Yadoms
                   ...
                   break;
                }
             case yApi::IYPluginApi::kEventUpdateConfiguration:
                {
                   // Configuration was updated
                   ...
                   break;
                }
             default:
                {
                   YADOMS_LOG(error) << "Unknown or unsupported message id " << context->getEventHandler().getEventId();
                   break;
                }
             }
          }
       }
       // Plugin must catch this end-of-thread exception to make its clean-up.
       // If no clean-up is necessary, still catch it, or Yadoms will consider
       // as a plugin failure.
       catch (boost::thread_interrupted&)
       {
          YADOMS_LOG(information) << "Thread is stopping...";
       }
    
       context->setPluginState(yApi::historization::EPluginState::kStopped);
    }

Note that all the code must be in a `try {} catch (boost::thread_interrupted&)` block, the only way to make Yadoms stop gracefully your plugin.

## The event handler
You can use the event handler for custom events or timers.
First declare the event IDs (note that some values are reserved for Yadoms, so custom ID values must begin with `yApi::IYPluginApi::kPluginFirstEventId`) :

    enum
    {
       kCustomEvent1Id = yApi::IYPluginApi::kPluginFirstEventId,
       kCustomEvent2Id
    };

We can for example create a periodic timer, sending an event every 30 seconds to event handler :

    context->getEventHandler().createTimer(kCustomEvent1Id, shared::event::CEventTimer::kPeriodic, boost::posix_time::seconds(30));

To receive the event, simply add, in the doWork function the case on your event ID :

    void CMyPlugin::doWork(boost::shared_ptr<yApi::IYPluginApi> context)
    {
       try
       {
          ...
          while (1)
          {
             // Wait for an event
             switch(context->getEventHandler().waitForEvents())
             {
             case yApi::IYPluginApi::kEventDeviceCommand:
                ...
                break;
             case yApi::IYPluginApi::kEventUpdateConfiguration:
                ...
                break;
             
             case kCustomEvent1Id:
                ... Put here the code to execute every 30 seconds ...
                break;
             
             default:
                {
                   YADOMS_LOG(error) << "Unknown or unsupported message id " << context->getEventHandler().getEventId();
                   break;
                }
             }
          }
       }
       catch (boost::thread_interrupted&)
       {
          YADOMS_LOG(information) << "Thread is stopping...";
       }
    }

# The configuration helper
We recommend you to write a configuration helper, the easier way to read a value from the configuration.

    class CMyPluginConfiguration
    {
    public:
    virtual ~CMyPluginConfiguration() {}
    
       //--------------------------------------------------------------
       /// \brief		   Load configuration data
       /// \param [in] data The data container
       //--------------------------------------------------------------
       void initializeWith(const shared::CDataContainer &data)
       {
          m_configuration.initializeWith(data);
       }
    
       //--------------------------------------------------------------
       // Your accessors
       //--------------------------------------------------------------
       std::string getConfiguredString() const
       {
          return m_configuration.get<std::string>("String");
       }
       std::string isAdvancedModeChecked() const
       {
          return m_configuration.get<bool>("AdvancedModeChecked");
       }
    
    private:
       yApi::YPluginConfiguration m_configuration;
    };

Note that the keys used here ("String", "AdvancedModeChecked") must be declared in the configuration schema in the package.json file.

##More help

To get more help, please visit [our forum](http://yadoms.com/forum/index.php?p=/categories/plugin-development).