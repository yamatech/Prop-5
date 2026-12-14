cmake_minimum_required(VERSION 3.22)
project(Prop-5 VERSION 1.0.1)

# Specify the JUCE directory (adjust according to your environment)
add_subdirectory(JUCE)

# Plugin definition (configured as VST3/Standalone synthesizer)
juce_add_plugin(Prop-5
    COMPANY_NAME "yamatech"
    PLUGIN_MANUFACTURER_CODE "Prop"
    PLUGIN_CODE "Prp5"
    FORMATS VST3 Standalone
    PRODUCT_NAME "Prop-5"
    ICON_BIG "${CMAKE_CURRENT_SOURCE_DIR}/Assets/icon.png"
    ICON_SMALL "${CMAKE_CURRENT_SOURCE_DIR}/Assets/icon.png"
    IS_SYNTH TRUE
    NEEDS_MIDI_INPUT TRUE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
)

# ==========================================================
# Explicitly generate JuceHeader.h and add it to the include path
juce_generate_juce_header(Prop-5)

# Suppress character encoding warnings (C4819) on Windows (MSVC)
if(MSVC)
    target_compile_options(Prop-5 PRIVATE /utf-8 /wd4819)
endif()

# Avoid VST2 compatibility check errors (set to 0 for a new plugin)
# Disable unused web browser and network features (avoids build errors due to GTK/WebKit and CURL dependencies on Linux)
target_compile_definitions(Prop-5 PUBLIC 
    JUCE_VST3_CAN_REPLACE_VST2=0
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
)
# ==========================================================

# Specify C++17 standard
target_compile_features(Prop-5 PUBLIC cxx_std_17)

# Add source files
target_sources(Prop-5 PRIVATE
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp
    Source/DSP/Voice.cpp
    Source/DSP/Oscillator.cpp
    Source/DSP/Envelope.cpp
    Source/DSP/LadderFilter.cpp
    # Source/DSP/LFO.cpp
    # Source/DSP/Arpeggiator.cpp
    Source/PropLookAndFeel.cpp
    # Source/UI/KnobComponent.cpp
)

# Link JUCE modules
target_link_libraries(Prop-5 PRIVATE
    juce::juce_audio_basics
    juce::juce_audio_devices
    juce::juce_audio_formats
    juce::juce_audio_plugin_client
    juce::juce_audio_processors
    juce::juce_audio_utils
    juce::juce_core
    juce::juce_data_structures
    juce::juce_events
    juce::juce_graphics
    juce::juce_gui_basics
    juce::juce_gui_extra
    juce::juce_dsp
)

# Add header search path
target_include_directories(Prop-5 PRIVATE Source)

# Fallback for Linux distributions that require CURL
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    find_package(CURL QUIET)
    if(CURL_FOUND)
        target_link_libraries(Prop-5 PRIVATE CURL::libcurl)
    endif()
endif()

# Remove custom folder icon from the VST3 bundle on Windows
# (Prevents the VST3 folder itself from having a custom icon, restoring normal folder appearance)
if(WIN32)
    if(TARGET Prop-5_VST3)
        set(vst3_dir "${CMAKE_BINARY_DIR}/Prop-5_artefacts/$<CONFIG>/VST3/Prop-5.vst3")
        add_custom_command(TARGET Prop-5_VST3 POST_BUILD
            COMMAND attrib -s "${vst3_dir}"
            COMMAND ${CMAKE_COMMAND} -E remove "${vst3_dir}/desktop.ini"
            COMMAND ${CMAKE_COMMAND} -E remove "${vst3_dir}/Plugin.ico"
            COMMENT "Removing custom folder icon from VST3 bundle..."
            VERBATIM
        )
    endif()
endif()
