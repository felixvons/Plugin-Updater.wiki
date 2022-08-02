Welcome to the Plugin-Updater wiki!

Update existing QGIS plugin
```python
from pathlib import Path
plugin = Path(__file__).parent.name
from qgis.core import QgsNetworkAccessManager
QgsNetworkAccessManager.instance().cache().clear()
QgsNetworkAccessManager.instance().clearAccessCache()
QgsNetworkAccessManager.instance().clearConnectionCache()

from pyplugin_installer import instance
from qgis.utils import updateAvailablePlugins, reloadPlugin
pluginInstaller = instance()
pluginInstaller.fetchAvailablePlugins(True)
updateAvailablePlugins()
pluginInstaller.installPlugin(plugin, quiet=True)
reloadPlugin(plugin)
```