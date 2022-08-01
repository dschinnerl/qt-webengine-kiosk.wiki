* For this to work you need to update `packages/qt-webkit-kiosk`:
  * Just remove `qt-webkit-kiosk.hash` (yeah, dirty).
  * Update `qt-webkit-kiosk.mk` to reference proper repository. Also Qt update dependencies (`QT_WEBKIT_KIOSK_DEPENDENCIES = qt5webengine qt5multimedia`) since we use webengine now.