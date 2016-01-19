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


# The configuration helper