```mermaid
erDiagram
	Group ||--|| ExcelFile : ""
	ExcelFile ||--o{ ExcelData : ""
	CopyGroup ||--o{ GptCopy : ""
	User {
		Long userId PK
		String username
		String password
	}
	Group {
		Long groupId PK
		Long excelId FK
		String groupName
		Boolean likeCheck
		LocalDateTime dateStart "?"
		LocalDateTime dateEnd "?"
		LocalDateTime createdAt
	}
	ExcelFile {
		Long excelFileId PK
		String excelFileName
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
		String copyGroupName
		String tag
		String brandName
		String productName
		String keyword
		String type
		Boolean likeCheck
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