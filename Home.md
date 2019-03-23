remove primary key using dynamic query


> ****DECLARE @table NVARCHAR(512), @sql NVARCHAR(MAX);****

> ****SELECT @table = N'dbo.Student';****

> ****SELECT @sql = 'ALTER TABLE ' + @table ****
>     ****+ ' DROP CONSTRAINT ' + name + ';'****
>     ****FROM sys.key_constraints****
>     ****WHERE [type] = 'PK'****
>     ****AND [parent_object_id] = OBJECT_ID(@table);****

> ****EXEC sp_executeSQL @sql;****



assign multiple primary key using query or scripts



ALTER TABLE dbo.tbl_AttributeDetails DROP CONSTRAINT PK_tbl_AttributeDetails;
GO

 ALTER TABLE dbo.tbl_AttributeDetails alter column [Attribute_CompanyID] int NOT NULL
go
ALTER TABLE dbo.tbl_AttributeDetails alter column [Attribute_BranchID] int NOT NULL
go
ALTER TABLE dbo.tbl_AttributeDetails alter column [Attribute_PosId] int NOT NULL
go
--ALTER TABLE dbo.tbl_AlphaNumerical alter column [AccSalesMasterDT_PosId] int NOT NULL
--go
alter table dbo.tbl_AttributeDetails add

 CONSTRAINT [PK_tbl_AttributeDetails] PRIMARY KEY CLUSTERED 
(
	[Attribute_ID] ASC,
	[Attribute_CompanyID] ASC,
	[Attribute_PosId] ASC,
	[Attribute_BranchID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
go