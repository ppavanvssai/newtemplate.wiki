{
  "$schema": "https://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    
    "vnetName": {
      "type": "string",
      "defaultValue": "sentia_VNet",
      "metadata": {
        "description": "Name of the virtual network"
      }
    },
    "vnetAddressPrefix": {
      "type": "string",
      "defaultValue": "172.16.0.0/16",
      "metadata": {
        "description": "Address prefix for the virtual network"
      }
    },
    "subnet1Name": {
      "type": "string",
      "defaultValue": "sentia_subnet1",
      "metadata": {
        "description": "Name of the first subnet in the VNet"
      }
    },
    "subnet1Prefix": {
      "type": "string",
      "defaultValue": "172.16.1.0/24",
      "metadata": {
        "description": "Address prefix for subnet1"
      }
    },
    "subnet2Name": {
      "type": "string",
      "defaultValue": "sentia_subnet2",
      "metadata": {
        "description": "Name of the second subnet in the VNet"
      }
    },
    "subnet2Prefix": {
      "type": "string",
      "defaultValue": "172.16.2.0/24",
      "metadata": {
        "description": "Address prefix for subnet2"
      }
    },
	"subnet3Name": {
      "type": "string",
      "defaultValue": "sentia_subnet3",
      "metadata": {
        "description": "Name of the second subnet in the VNet"
      }
    },
    "subnet3Prefix": {
      "type": "string",
      "defaultValue": "172.16.3.0/24",
      "metadata": {
        "description": "Address prefix for subnet3"
      }
    },
    "storageAccountType": {
      "type": "string",
      "defaultValue": "Standard_LRS",
      "metadata": {
        "description": "Geo-replication type of Storage account"
      },
      "allowedValues": [
        "Standard_LRS",
        "Standard_GRS",
        "Standard_ZRS",
        "Premium_LRS"
      ]
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "Location for all resources."
      }
    }
  },
  "variables": {
    "storageAccountName": "[uniqueString(resourceGroup().id)]",
    
    "subnetId": [
      "[resourceId('Microsoft.Network/virtualNetworks/subnets', parameters('vnetName'), parameters('subnet1Name'))]",
      "[resourceId('Microsoft.Network/virtualNetworks/subnets', parameters('vnetName'), parameters('subnet2Name'))]",
	  "[resourceId('Microsoft.Network/virtualNetworks/subnets', parameters('vnetName'), parameters('subnet3Name'))]"
    ]
  },
  "resources": [
    {
      "apiVersion": "2017-09-01",
      "type": "Microsoft.Network/virtualNetworks",
      "name": "[parameters('vnetName')]",
      "location": "[parameters('location')]",
      "properties": {
        "addressSpace": {
          "addressPrefixes": [
            "[parameters('vnetAddressPrefix')]"
          ]
        },
        "subnets": [
          {
            "name": "subnet1",
            "properties": {
              "addressPrefix": "[parameters('subnet1Prefix')]",
              "serviceEndpoints": [
                {
                  "service": "Microsoft.Storage"
                }
              ]
            }
          },
          {
            "name": "subnet2",
            "properties": {
              "addressPrefix": "[parameters('subnet2Prefix')]"
            }
          },
		  {
            "name": "subnet3",
            "properties": {
              "addressPrefix": "[parameters('subnet3Prefix')]"
            }
          }
        ]
      }
    },
      
    {
      "type": "Microsoft.Storage/storageAccounts",
      "name": "[concat('sentia',variables('storageAccountName'))]",
      "apiVersion": "2017-06-01",
      "location": "[parameters('location')]",
	  "tags":{"Company":"Sentia", "Environment":"Test"},
      "dependsOn": [
        "[concat('Microsoft.Network/virtualNetworks/', parameters('vnetName'))]"
      ],
      "sku": {
        "name": "[parameters('storageAccountType')]"
      },
      "kind": "Storage"
         } 
  ]
}
