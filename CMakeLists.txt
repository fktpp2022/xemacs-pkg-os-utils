# os-utils - Miscellaneous O/S utilities.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-os-utils VERSION 1.44 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_os-utils "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME os-utils
  VERSION 1.44
  PKG_TYPE single-file
  CATEGORY standard
  REQUIRES xemacs-base
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    arc-mode.elc background.elc crypt.elc ftelnet.elc inf-lisp.elc
    jka-compr.elc kermit.elc ledit.elc mchat.elc rlogin.elc
    spell.elc ssh.elc tar-mode.elc telnet.elc terminal.elc uncompress.elc

  STANDARD_DOCS
)
