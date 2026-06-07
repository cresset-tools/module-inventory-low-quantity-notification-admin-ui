# Magento_InventoryLowQuantityNotificationAdminUi (modulargento fork)

Cresset fork of `magento/module-inventory-low-quantity-notification-admin-ui`,
decoupled from `Magento_Reports`: the low-stock report export controllers
(`ExportLowstockCsv`, `ExportLowstockExcel`) extend `Magento\Backend\App\Action`
and inject the file factory directly instead of the Reports product report
controller base, so the MSI admin UI stays installable when `Magento_Reports`
is removed. (The low-stock report itself is a Reports-menu feature and is
unavailable without it.)
