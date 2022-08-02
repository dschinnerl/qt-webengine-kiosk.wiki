* For this to work you need to update `packages/qt-webkit-kiosk`:
  * Just remove `qt-webkit-kiosk.hash` (yeah, dirty).
  * Update `qt-webkit-kiosk.mk` to reference proper repository. Also Qt update dependencies (`QT_WEBKIT_KIOSK_DEPENDENCIES = qt5webengine qt5multimedia`) since we use webengine now.
  * Update `package/qt-webkit-kiosk/Config.in` to change `select BR2_PACKAGE_QT5WEBKIT` to `select BR2_PACKAGE_QT5WEBENGINE`. (Yeah, some other things should be udpated there too, I guess.)