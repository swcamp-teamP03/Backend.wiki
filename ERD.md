```mermaid
erDiagram
        User ||--o{ CustomerGroup : ""
        User ||--o{ CopyGroup : ""
	CustomerGroup  ||--o{ CustomerGroupProperty : ""
	CustomerGroup ||--|| ExcelFile : ""
	ExcelFile ||--o{ ExcelData : ""
	CopyGroup ||--o{ GptCopy : ""
	User {
		Long userId PK
		String username
		String password
	}
	CustomerGroup {
		Long customerGroupId PK
                Long userId FK
		String groupName
		Boolean favorite
		LocalDateTime dateStart "?"
		LocalDateTime dateEnd "?"
		LocalDateTime createdAt
	}
        CustomerGroupProperty {
		Long customerGroupPropertyId PK
		Long customerGroupId FK
		String propertyName
		String propertyValue
	}
	ExcelFile {
		Long excelFileId PK
		Long customerGroupId FK
		String excelFileOrgName
		String excelFileSavedName
		String excelFileSavedPath
		String excelFileSize
		LocalDateTime createdAt
	}
	ExcelData {
		Long excelDataId PK
		Long excelFileId FK
		String phoneNumber
	}
	CopyGroup {
		Long copyGroupId PK
                Long userId FK
		String copyGroupName
		String tag
		String brandName
		String productName
		String keyword
		String type
		Boolean favorite
		Integer createCount
		Integer copyLength
	}
	GptCopy {
		Long gptCopyId PK
		Long copyGroupId FK
		String content
		String state
	}
```