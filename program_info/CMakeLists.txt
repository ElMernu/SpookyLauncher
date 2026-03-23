if(UNIX)
    find_package(PkgConfig)
    if(PkgConfig_FOUND)
        pkg_search_module(SCDOC scdoc)
        if(SCDOC_FOUND)
            pkg_get_variable(SCDOC_SCDOC scdoc scdoc)
        endif()
    endif()
endif()

set(Launcher_CommonName "SpookyLauncher")
set(Launcher_DisplayName "Spooky Launcher")
set(Launcher_AppID "org.spookylauncher.SpookyLauncher")
set(Launcher_Domain "spookylauncher.local")
set(Launcher_Git "https://github.com/ElMernu/SpookyLauncher")

set(Launcher_Name "${Launcher_CommonName}" PARENT_SCOPE)
set(Launcher_DisplayName "${Launcher_DisplayName}" PARENT_SCOPE)
set(Launcher_Domain "${Launcher_Domain}" PARENT_SCOPE)
set(Launcher_Git "${Launcher_Git}" PARENT_SCOPE)

set(Launcher_SVGFileName "${Launcher_AppID}.svg")
set(Launcher_Copyright "© 2026 ElMernu\\nBased on Prism Launcher, PolyMC, and MultiMC")
set(Launcher_Copyright_Mac "© 2026 ElMernu, based on Prism Launcher, PolyMC, and MultiMC" PARENT_SCOPE)
set(Launcher_Copyright "${Launcher_Copyright}" PARENT_SCOPE)
set(Launcher_UserAgent "${Launcher_CommonName}/${Launcher_VERSION_NAME}" PARENT_SCOPE)
set(Launcher_ConfigFile "${Launcher_APP_BINARY_NAME}.cfg" PARENT_SCOPE)
set(Launcher_AppID "${Launcher_AppID}" PARENT_SCOPE)
set(Launcher_SVGFileName "${Launcher_SVGFileName}" PARENT_SCOPE)

set(Launcher_Desktop "program_info/${Launcher_AppID}.desktop" PARENT_SCOPE)
set(Launcher_MIMEInfo "program_info/${Launcher_AppID}.xml" PARENT_SCOPE)
set(Launcher_MetaInfo "program_info/${Launcher_AppID}.metainfo.xml" PARENT_SCOPE)
set(Launcher_PNG_256 "program_info/${Launcher_AppID}_256.png" PARENT_SCOPE)
set(Launcher_SVG "program_info/${Launcher_SVGFileName}" PARENT_SCOPE)
set(Launcher_Branding_ICNS "program_info/${Launcher_APP_BINARY_NAME}.icns" PARENT_SCOPE)
set(Launcher_Branding_MAC_ICON "program_info/PrismLauncher.icon" PARENT_SCOPE)
set(Launcher_Branding_ICO "program_info/${Launcher_APP_BINARY_NAME}.ico")
set(Launcher_Branding_ICO "${Launcher_Branding_ICO}" PARENT_SCOPE)
set(Launcher_Branding_WindowsRC "program_info/${Launcher_APP_BINARY_NAME}.rc" PARENT_SCOPE)
set(Launcher_Branding_LogoQRC "program_info/${Launcher_APP_BINARY_NAME}.qrc" PARENT_SCOPE)
set(Launcher_Authors "ElMernu")

set(Launcher_Desktop_Source "org.prismlauncher.PrismLauncher.desktop.in")
set(Launcher_MetaInfo_Source "org.prismlauncher.PrismLauncher.metainfo.xml.in")
set(Launcher_MIMEInfo_Source "org.prismlauncher.PrismLauncher.mime.xml")
set(Launcher_SVG_Source "org.prismlauncher.PrismLauncher.svg")
set(Launcher_PNG_256_Source "org.prismlauncher.PrismLauncher_256.png")
set(Launcher_WindowsRC_Source "prismlauncher.rc.in")
set(Launcher_LogoQRC_Source "prismlauncher.qrc.in")
set(Launcher_Manifest_Source "prismlauncher.manifest.in")
set(Launcher_ICO_Source "prismlauncher.ico")
set(Launcher_ICNS_Source "prismlauncher.icns")
set(Launcher_ManPage_Source "prismlauncher.6.scd.in")

set(Launcher_Portable_File "program_info/portable.txt" PARENT_SCOPE)

configure_file(${Launcher_Desktop_Source} ${Launcher_AppID}.desktop)
configure_file(${Launcher_MetaInfo_Source} ${Launcher_AppID}.metainfo.xml)
configure_file(${Launcher_WindowsRC_Source} ${Launcher_APP_BINARY_NAME}.rc @ONLY)
configure_file(${Launcher_LogoQRC_Source} ${Launcher_APP_BINARY_NAME}.qrc @ONLY)
configure_file(${Launcher_Manifest_Source} ${Launcher_APP_BINARY_NAME}.manifest @ONLY)
configure_file(${Launcher_ICO_Source} ${Launcher_APP_BINARY_NAME}.ico COPYONLY)
configure_file(${Launcher_ICNS_Source} ${Launcher_APP_BINARY_NAME}.icns COPYONLY)
configure_file(${Launcher_SVG_Source} ${Launcher_SVGFileName} COPYONLY)
configure_file(${Launcher_PNG_256_Source} ${Launcher_AppID}_256.png COPYONLY)
configure_file(${Launcher_MIMEInfo_Source} ${Launcher_AppID}.xml COPYONLY)

if(MSVC)
    set(Launcher_MSVC_Redist_NSIS_Section [=[
!ifdef haveNScurl
Section "Visual Studio Runtime"
    Var /GLOBAL vc_redist_exe
    ${If} ${IsNativeARM64}
        StrCpy $vc_redist_exe "vc_redist.arm64.exe"
    ${Else}
        StrCpy $vc_redist_exe "vc_redist.x64.exe"
    ${EndIf}
    DetailPrint 'Downloading Microsoft Visual C++ Redistributable...'
    NScurl::http GET "https://aka.ms/vs/17/release/$vc_redist_exe" "$INSTDIR\vc_redist\$vc_redist_exe" /INSIST /CANCEL /Zone.Identifier /END
    Pop $0
    ${If} $0 == "OK"
        DetailPrint "Download successful"
        ExecWait "$INSTDIR\vc_redist\$vc_redist_exe /install /passive /norestart"
    ${Else}
        DetailPrint "Download failed with error $0"
    ${EndIf}
SectionEnd
!endif
]=])
endif()

configure_file(win_install.nsi.in win_install.nsi @ONLY)

if(SCDOC_FOUND)
    configure_file(${Launcher_ManPage_Source} ${Launcher_APP_BINARY_NAME}.6.scd @ONLY)

    set(in_scd "${CMAKE_CURRENT_BINARY_DIR}/${Launcher_APP_BINARY_NAME}.6.scd")
    set(out_man "${CMAKE_CURRENT_BINARY_DIR}/${Launcher_APP_BINARY_NAME}.6")
    add_custom_command(
        DEPENDS "${in_scd}"
        OUTPUT "${out_man}"
        COMMAND ${SCDOC_SCDOC} < "${in_scd}" > "${out_man}"
    )
    add_custom_target(man ALL DEPENDS ${out_man})
    set(Launcher_ManPage "program_info/${Launcher_APP_BINARY_NAME}.6" PARENT_SCOPE)
endif()
