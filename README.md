# Install Client

[![Quality checks](https://github.com/MVladislav/ansible-install-client/actions/workflows/quality.yml/badge.svg)](https://github.com/MVladislav/ansible-install-client/actions/workflows/quality.yml)
[![Ansible Molecule Test](https://github.com/MVladislav/ansible-install-client/actions/workflows/ci.yml/badge.svg)](https://github.com/MVladislav/ansible-install-client/actions/workflows/ci.yml)

- [Install Client](#install-client)
  - [Role Variables](#role-variables)
  - [App list for possible install](#app-list-for-possible-install)
  - [Dependencies](#dependencies)
  - [Example Playbook](#example-playbook)
  - [License](#license)
  - [Resources](#resources)

---

See the [ansible-env-setup playbooks](https://github.com/MVladislav/ansible-env-setup/tree/main/playbooks) for examples of using this role.

Molecule CI scenarios:

- Ubuntu 22.04
- Ubuntu 24.04
- Ubuntu 26.04

CI runs each listed scenario. Run these scenarios locally before applying role changes to real hosts.

## Role Variables

```yml
clients:
  - name: "{{ ansible_user }}"
    setup: true # if client should be setup with additional tools and gui (default true)

# ------------------------------------------------------------------------------
# application download from source, which needs to be updated manually
# also check section under "install_client_gdm_gui_setup" for manual update
# NOTE: https://www.virtualbox.org/wiki/Linux_Downloads
install_client_links_to_check_update_virtualbox: https://download.virtualbox.org/virtualbox/7.2.14/virtualbox-7.2_7.2.14-174565~Ubuntu~resolute_amd64.deb
# NOTE: https://www.veracrypt.fr/en/Downloads.html
install_client_links_to_check_update_veracrypt: https://launchpad.net/veracrypt/trunk/1.26.29/+download/veracrypt-1.26.29-Ubuntu-26.04-amd64.deb
install_client_links_to_check_update_veracrypt_cli: https://launchpad.net/veracrypt/trunk/1.26.29/+download/veracrypt-console-1.26.29-Ubuntu-26.04-amd64.deb
# NOTE: curl -s https://api.github.com/repos/brimdata/zui/releases/latest | grep "http.*\.deb" | cut -d '"' -f 4
install_client_links_to_check_update_brim: https://github.com/brimdata/zui/releases/download/v1.18.0/zui_1.18.0_amd64.deb
# NOTE: link should be latest version
install_client_links_to_check_update_portmaster: https://updates.safing.io/latest/linux_amd64/packages/portmaster-installer.deb
# NOTE: curl -s https://api.github.com/repos/logseq/logseq/releases/latest | grep "http.*\.AppImage" | cut -d '"' -f 4
install_client_links_to_check_update_logseq: https://github.com/logseq/logseq/releases/download/2.0.1/Logseq-linux-x86_64-2.0.1.AppImage
install_client_links_to_check_update_logseq_checksum: 49de367078b37670febdb987e562b75dee1e1ae96c28bfb8738779c42297dd0c
# NOTE: curl -s https://api.github.com/repos/Ultimaker/Cura/releases/latest | grep "http.*linux.*\.AppImage\"" | cut -d '"' -f 4
install_client_links_tp_check_update_ultimaker: https://github.com/Ultimaker/Cura/releases/download/5.13.0/UltiMaker-Cura-5.13.0-linux-X64.AppImage
install_client_links_tp_check_update_ultimaker_checksum: 100f068127b2598167f00ba4db0e0699ded45adf97bbab2d22ff171a1e1ecc40

install_client_config:
  # GNOME ---------------------------------
  gnome_gui_setup: false # NOTE: activates gui setup below. depends on clients[...].setup
  # gnome_gui_setup_dependencies: false
  gnome_gui_setup_extensions: false
  gnome_gui_setup_extensions_git_blur_shell: false
  gnome_gui_setup_extensions_git_burn_window: false
  gnome_gui_setup_extensions_git_dash_to_panel: false
  gnome_gui_setup_keybinding: false
  gnome_gui_setup_overlay: false
  gnome_terminal_setup_overlay: false
  # APT -----------------------------------
  apt_ubuntu: false
  apt_codec: false
  apt_gnome: false
  apt_flatpak: false
  apt_vpn_resolvconf: false
  apt_vpn_wireguard: false
  apt_vpn_openvpn: false
  apt_vpn_openconnect: false
  apt_vpn_l2tp: false
  apt_gnome_boxes: false
  apt_papers: false
  apt_texmaker: false
  apt_loupe: false
  apt_connections: false
  apt_virt_viewer: false
  apt_logitech_unifying_solaar: false
  apt_mpv: false
  # DPKG ----------------------------------
  dpkg_virtualbox: false
  dpkg_veracrypt: false
  dpkg_veracrypt_cli: false
  dpkg_brim: false
  dpkg_portmaster: false
  # DIST KEY ------------------------------
  distribution_key_virtualbox: false
  distribution_key_1password_cli: false
  distribution_key_tuxedo: false
  # APPIMAGE ------------------------------
  app_image_logseq: false
  app_image_ultimaker: false
  # SNAP ----------------------------------
  snap_brave: false
  snap_chromium: false
  snap_firefox: false
  snap_1password: false
  snap_keepassxc: false
  snap_yubioath: false
  snap_denaro: false
  snap_foliate: false
  snap_libreoffice: false
  snap_newsflash: false
  snap_okular: false
  snap_onlyoffice: false
  snap_thunderbird: false
  snap_xournalpp: false
  snap_zoom: false
  snap_discord: false
  snap_jdownloader: false
  snap_signal: false
  snap_telegram: false
  snap_blender: false
  snap_darktable: false
  snap_drawio: false
  snap_gimp: false
  snap_inkscape: false
  snap_krita: false
  snap_loupe: false
  snap_lunacy: false
  snap_upscayl: false
  snap_amberol: false
  snap_haruna: false
  snap_obs: false
  snap_parabolic: false
  snap_video_trimmer: false
  snap_vlc: false
  snap_moosync: false
  snap_spotify: false
  snap_android_studio: false
  snap_beekeeper_studio: false
  snap_code: false
  snap_dbeaver: false
  snap_gnome_boxes: false
  snap_insomnia: false
  snap_postman: false
  snap_remmina: false
  snap_rpi_imager: false
  snap_ghidra: false
  snap_zaproxy: false
  snap_mqtt_explorer: false
  snap_UBports: false
  snap_fbreader: false
  # FLATPAK -------------------------------
  flatpak_brave: false
  flatpak_chromium: false
  flatpak_firefox: false
  flatpak_librewolf: false
  flatpak_1password: false
  flatpak_keepassxc: false
  flatpak_yubioath: false
  flatpak_denaro: false
  flatpak_flameshot: false
  flatpak_foliate: false
  flatpak_libreoffice: false
  flatpak_newsflash: false
  flatpak_okular: false
  flatpak_onlyoffice: false
  flatpak_thunderbird: false
  flatpak_xournalpp: false
  flatpak_zoom: false
  flatpak_discord: false
  flatpak_jdownloader: false
  flatpak_signal: false
  flatpak_telegram: false
  flatpak_blender: false
  flatpak_darktable: false
  flatpak_drawio: false
  flatpak_gimp: false
  flatpak_inkscape: false
  flatpak_krita: false
  flatpak_loupe: false
  flatpak_lunacy: false
  flatpak_upscayl: false
  flatpak_amberol: false
  flatpak_haruna: false
  flatpak_showtime: false
  flatpak_totem: false
  flatpak_obs: false
  flatpak_parabolic: false
  flatpak_video_trimmer: false
  flatpak_vlc: false
  flatpak_moosync: false
  flatpak_spotify: false
  flatpak_android_studio: false
  flatpak_beekeeper_studio: false
  flatpak_code: false
  flatpak_dbeaver: false
  flatpak_insomnia: false
  flatpak_postman: false
  flatpak_remmina: false
  flatpak_rpi_imager: false
  flatpak_ghidra: false
  flatpak_zaproxy: false
  flatpak_extension_manager: false
  flatpak_lact: false
  flatpak_missioncenter: false
  flatpak_cryptomator: false
  flatpak_flatseal: false
  flatpak_pika_backup: false
  flatpak_anydesk: false
  flatpak_ausweisapp2: false
  flatpak_easy_effects: false
  flatpak_filezilla: false
  flatpak_logseq: false
  flatpak_papers: false
  flatpak_planify: false
  flatpak_solaar: false
  flatpak_warp: false
  flatpak_session: false
  flatpak_threemaqt: false
  flatpak_conjure: false
  flatpak_peek: false
  flatpak_ultimaker: false
  flatpak_constrict: false
  flatpak_girens: false
  flatpak_mpv: false
  flatpak_parsec: false
  flatpak_coppwr: false
  flatpak_helvum: false
  flatpak_jamesdsp: false
  flatpak_heroic: false
  flatpak_lutris: false
  flatpak_proton_up: false
  flatpak_protonplus: false
  flatpak_steam: false
  flatpak_arduinoide: false
  flatpak_betaflightconfigurator: false
  flatpak_fritzing: false
  flatpak_gnome_boxes: false
  flatpak_mongodb_compass: false
  flatpak_sublimetext: false
  flatpak_zed: false
  flatpak_connections: false
  flatpak_virt_viewer: false
  flatpak_wireshark: false
  # OTHER --------------------------------
  vs_code_ext: false # NOTE: depends on clients[...].setup
  firefox_setup: false # NOTE: will add arkenfox user.js, check it when you not want the default from git. depends on clients[...].setup
  inst_fonts: false # NOTE: depends on clients[...].setup
```

## App list for possible install

Each row is one app or a `*` group of related apps. Enable a row by setting the flag named after its method: `apt_*`, `snap_*`, `flatpak_*`, `dpkg_*`, `distribution_key_*` or `app_image_*`; per-user features use `gnome_*`, `vs_code_ext`, `firefox_setup` and `inst_fonts`. The complete flag list with defaults is in the YAML block above.

`x` = supported method, `TODO` = planned, `*` = grouped flag.

| App                    | snap | flathub | dpkg | dist_key | app image | apt  | Enable flag                                                       | topic   |
| :--------------------- | :--: | :-----: | :--: | :------: | :-------: | :--: | :---------------------------------------------------------------- | :------ |
| ubuntu                 |      |         |      |          |           |  x   | apt_ubuntu                                                        | system  |
| codec\*                |      |         |      |          |           |  x   | apt_codec                                                         | system  |
| gnome\*                |      |         |      |          |           |  x   | apt_gnome                                                         | system  |
| flatpak\*              |      |         |      |          |           |  x   | apt_flatpak                                                       | system  |
| fonts\*                |      |         |      |          |           |  x   | inst_fonts                                                        | system  |
| texmaker               |      |         |      |          |           |  x   | apt_texmaker                                                      | office  |
| vpn_resolvconf         |      |         |      |          |           |  x   | apt_vpn_resolvconf                                                | vpn     |
| vpn_l2tp\*             |      |         |      |          |           |  x   | apt_vpn_l2tp                                                      | vpn     |
| vpn_openvpn\*          |      |         |      |          |           |  x   | apt_vpn_openvpn                                                   | vpn     |
| vpn_openconnect\*      |      |         |      |          |           |  x   | apt_vpn_openconnect                                               | vpn     |
| vpn_wireguard          |      |         |      |          |           |  x   | apt_vpn_wireguard                                                 | vpn     |
| veracrypt              |      |         |  x   |          |           |      | dpkg_veracrypt, dpkg_veracrypt_cli                                | secure  |
| veracrypt_cli          |      |         |  x   |          |           |      | dpkg_veracrypt_cli                                                | secure  |
| virtualbox             |      |         |  x   |    x     |           |      | distribution_key_virtualbox, dpkg_virtualbox                      | dev     |
| 1password_cli          |      |         |      |    x     |           |      | distribution_key_1password_cli                                    | secure  |
| tuxedo                 |      |         |      |    x     |           |      | distribution_key_tuxedo                                           | sys     |
| portmaster             |      |         |  x   |          |           |      | dpkg_portmaster                                                   | secure  |
| brim                   |      |         |  x   |          |           |      | dpkg_brim                                                         | pen     |
| brave                  |  x   |    x    |      |          |           |      | snap_brave                                                        | browser |
| chromium               |  x   |    x    |      |          |           |      | snap_chromium                                                     | browser |
| firefox                |  x   |    x    |      |          |           |      | firefox_setup, flatpak_firefox, snap_firefox                      | browser |
| librewolf              |      |    x    |      |          |           |      | flatpak_librewolf                                                 | browser |
| 1password              |  x   |    x    |      |          |           |      | distribution_key_1password_cli, flatpak_1password, snap_1password | secure  |
| keepassxc              |  x   |    x    |      |          |           |      | snap_keepassxc                                                    | secure  |
| yubioath               |  x   |    x    |      |          |           |      | flatpak_yubioath, snap_yubioath                                   | secure  |
| denaro                 |  x   |    x    |      |          |           |      | snap_denaro                                                       | office  |
| flameshot              |      |    x    |      |          |           |      | flatpak_flameshot                                                 | office  |
| foliate                |  x   |    x    |      |          |           |      | snap_foliate                                                      | office  |
| libreoffice            |  x   |    x    |      |          |           |      | snap_libreoffice                                                  | office  |
| newsflash              |  x   |    x    |      |          |           |      | snap_newsflash                                                    | office  |
| okular                 |  x   |    x    |      |          |           |      | snap_okular                                                       | office  |
| onlyoffice             |  x   |    x    |      |          |           |      | flatpak_onlyoffice, snap_onlyoffice                               | office  |
| thunderbird            |  x   |    x    |      |          |           |      | snap_thunderbird                                                  | office  |
| xournalpp              |  x   |    x    |      |          |           |      | snap_xournalpp                                                    | office  |
| zoom                   |  x   |    x    |      |          |           |      | flatpak_zoom, snap_zoom                                           | office  |
| discord                |  x   |    x    |      |          |           |      | snap_discord                                                      | social  |
| jdownloader            |  x   |    x    |      |          |           |      | flatpak_jdownloader, snap_jdownloader                             | social  |
| signal                 |  x   |    x    |      |          |           |      | flatpak_signal, snap_signal                                       | social  |
| telegram               |  x   |    x    |      |          |           |      | flatpak_telegram, snap_telegram                                   | social  |
| blender                |  x   |    x    |      |          |           |      | snap_blender                                                      | design  |
| darktable              |  x   |    x    |      |          |           |      | snap_darktable                                                    | design  |
| drawio                 |  x   |    x    |      |          |           |      | snap_drawio                                                       | design  |
| gimp                   |  x   |    x    |      |          |           |      | snap_gimp                                                         | design  |
| inkscape               |  x   |    x    |      |          |           |      | snap_inkscape                                                     | design  |
| krita                  |  x   |    x    |      |          |           |      | snap_krita                                                        | design  |
| loupe                  |  x   |    x    |      |          |           |  xx  | apt_loupe, snap_loupe                                             | design  |
| lunacy                 |  x   |    x    |      |          |           |      | snap_lunacy                                                       | design  |
| upscayl                |  x   |   xx    |      |          |           |      | snap_upscayl                                                      | design  |
| amberol                |  x   |    x    |      |          |           |      | snap_amberol                                                      | video   |
| haruna                 |  x   |    x    |      |          |           |      | snap_haruna                                                       | video   |
| obs                    |  x   |   xx    |      |          |           |      | flatpak_obs, snap_obs                                             | video   |
| parabolic              |  x   |    x    |      |          |           |      | flatpak_parabolic, snap_parabolic                                 | video   |
| video_trimmer          |  x   |    x    |      |          |           |      | snap_video_trimmer                                                | video   |
| vlc                    |  x   |    x    |      |          |           |      | snap_vlc                                                          | video   |
| moosync                |  x   |    x    |      |          |           |      | snap_moosync                                                      | music   |
| spotify                |  x   |    x    |      |          |           |      | snap_spotify                                                      | music   |
| android_studio         |  x   |    x    |      |          |           |      | snap_android_studio                                               | dev     |
| beekeeper_studio       |  x   |    x    |      |          |           |      | snap_beekeeper_studio                                             | dev     |
| code                   |  x   |    x    |      |          |           |      | flatpak_code, snap_code                                           | dev     |
| dbeaver                |  x   |    x    |      |          |           |      | flatpak_dbeaver, snap_dbeaver                                     | dev     |
| gnome_boxes            |  x   |    x    |      |          |           |  x   | apt_gnome_boxes, snap_gnome_boxes                                 | dev     |
| insomnia               |  x   |    x    |      |          |           |      | snap_insomnia                                                     | dev     |
| postman                |  x   |    x    |      |          |           |      | snap_postman                                                      | dev     |
| remmina                |  x   |   xx    |      |          |           |      | snap_remmina                                                      | dev     |
| rpi_imager             |  x   |    x    |      |          |           |      | snap_rpi_imager                                                   | dev     |
| ghidra                 |  x   |   xx    |      |          |           |      | snap_ghidra                                                       | pen     |
| zaproxy                |  x   |    x    |      |          |           |      | snap_zaproxy                                                      | pen     |
| mqtt_explorer          |  x   |         |      |          |           |      | snap_mqtt_explorer                                                | dev     |
| UBports                |  x   |         |      |          |           |      | snap_UBports                                                      | dev     |
| fbreader               |  x   |         |      |          |           |      | snap_fbreader                                                     | office  |
| extension_manager      |      |   xx    |      |          |           |      | flatpak_extension_manager                                         | system  |
| lact                   |      |    x    |      |          |           |      | flatpak_lact                                                      | system  |
| missioncenter          |      |    x    |      |          |           |      | flatpak_missioncenter                                             | system  |
| cryptomator            |      |    x    |      |          |           |      | flatpak_cryptomator                                               | secure  |
| flatseal               |      |   xx    |      |          |           |      | flatpak_flatseal                                                  | secure  |
| pika_backup            |      |    x    |      |          |           |      | flatpak_pika_backup                                               | secure  |
| anydesk                |      |    x    |      |          |           |      | flatpak_anydesk                                                   | office  |
| ausweisapp2            |      |    x    |      |          |           |      | flatpak_ausweisapp2                                               | office  |
| easy_effects           |      |    x    |      |          |           |      | flatpak_easy_effects                                              | office  |
| filezilla              |      |    x    |      |          |           |      | flatpak_filezilla                                                 | office  |
| logseq                 |      |   xx    |      |          |     x     |      | app_image_logseq, flatpak_logseq                                  | office  |
| papers                 |      |    x    |      |          |           |  xx  | apt_papers, flatpak_papers                                        | office  |
| planify                |      |    x    |      |          |           |      | flatpak_planify                                                   | office  |
| solaar (logi)          |      |    x    |      |          |           |  x   | apt_logitech_unifying_solaar, flatpak_solaar                      | office  |
| warp                   |      |    x    |      |          |           |      | flatpak_warp                                                      | office  |
| session                |      |    x    |      |          |           |      | flatpak_session                                                   | social  |
| threemaqt              |      |    x    |      |          |           |      | flatpak_threemaqt                                                 | social  |
| conjure                |      |    x    |      |          |           |      | flatpak_conjure                                                   | design  |
| peek                   |      |    x    |      |          |           |      | flatpak_peek                                                      | design  |
| ultimaker              |      |   xx    |      |          |     x     |      | app_image_ultimaker, flatpak_ultimaker                            | design  |
| constrict              |      |    x    |      |          |           |      | flatpak_constrict                                                 | video   |
| girens                 |      |    x    |      |          |           |      | flatpak_girens                                                    | video   |
| mpv                    |      |    x    |      |          |           |  x   | apt_mpv, flatpak_mpv                                              | video   |
| parsec                 |      |    x    |      |          |           |      | flatpak_parsec                                                    | video   |
| showtime               |      |   xx    |      |          |           |      | flatpak_showtime                                                  | video   |
| totem                  |      |    x    |      |          |           |      | flatpak_totem                                                     | video   |
| coppwr                 |      |    x    |      |          |           |      | flatpak_coppwr                                                    | music   |
| helvum                 |      |    x    |      |          |           |      | flatpak_helvum                                                    | music   |
| jamesdsp               |      |    x    |      |          |           |      | flatpak_jamesdsp                                                  | music   |
| heroic                 |      |    x    |      |          |           |      | flatpak_heroic                                                    | game    |
| lutris                 |      |    x    |      |          |           |      | flatpak_lutris                                                    | game    |
| proton_up              |      |    x    |      |          |           |      | flatpak_proton_up                                                 | game    |
| protonplus             |      |    x    |      |          |           |      | flatpak_protonplus                                                | game    |
| steam                  |      |    x    |      |          |           |      | flatpak_steam                                                     | game    |
| arduinoide             |      |    x    |      |          |           |      | flatpak_arduinoide                                                | dev     |
| betaflightconfigurator |      |    x    |      |          |           |      | flatpak_betaflightconfigurator                                    | dev     |
| fritzing               |      |    x    |      |          |           |      | flatpak_fritzing                                                  | dev     |
| mongodb_compass        |      |    x    |      |          |           |      | flatpak_mongodb_compass                                           | dev     |
| sublimetext            |      |    x    |      |          |           |      | flatpak_sublimetext                                               | dev     |
| zed                    |      |    x    |      |          |           |      | flatpak_zed                                                       | dev     |
| connections            |      |    x    |      |          |           |  x   | apt_connections, flatpak_connections                              | dev     |
| virt_viewer            |      |    x    |      |          |           |  x   | apt_virt_viewer, flatpak_virt_viewer                              | dev     |
| wireshark              |      |    x    |      |          |           | TODO | flatpak_wireshark                                                 | pen     |

## Dependencies

Requires Ansible Core 2.14 or newer. Development dependencies are pinned in `requirements.txt`.

## Example Playbook

```yml
- hosts: clients
  roles:
    - role: install_client
      clients:
        - name: "{{ ansible_user }}"
          setup: true # if client should be setup with additional tools and gui (default true)
      install_client_config: [] # see list above for example
```

## License

MIT. See [LICENCE](LICENCE).

## Resources

- <https://github.com/arkenfox/user.js>
