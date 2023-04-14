
# Account

`USE [CashOut]
GO

ALTER TABLE [dbo].[Account] DROP CONSTRAINT [DF_Account_Status]
GO

ALTER TABLE [dbo].[Account] DROP CONSTRAINT [DF_Account_guid]
GO

/****** Object:  Table [dbo].[Account]    Script Date: 4/15/2023 12:00:50 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[Account]') AND type in (N'U'))
DROP TABLE [dbo].[Account]
GO

/****** Object:  Table [dbo].[Account]    Script Date: 4/15/2023 12:00:50 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Account](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NULL,
	[Username] [nvarchar](50) NULL,
	[Password] [nvarchar](50) NULL,
	[Status] [char](1) NULL,
 CONSTRAINT [PK_Account] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Account] ADD  CONSTRAINT [DF_Account_guid]  DEFAULT (newid()) FOR [guid]
GO

ALTER TABLE [dbo].[Account] ADD  CONSTRAINT [DF_Account_Status]  DEFAULT ((1)) FOR [Status]
GO
`

# Contact
`USE [CashOut]
GO

ALTER TABLE [dbo].[Contact] DROP CONSTRAINT [DF_Contact_Status]
GO

/****** Object:  Table [dbo].[Contact]    Script Date: 4/15/2023 12:06:35 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[Contact]') AND type in (N'U'))
DROP TABLE [dbo].[Contact]
GO

/****** Object:  Table [dbo].[Contact]    Script Date: 4/15/2023 12:06:35 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Contact](
	[id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NOT NULL,
	[FullName] [nvarchar](200) NULL,
	[FirstName] [nvarchar](64) NULL,
	[LastName] [nvarchar](64) NULL,
	[MiddleName] [nvarchar](64) NULL,
	[Email] [nvarchar](254) NULL,
	[PhoneNo] [nvarchar](15) NULL,
	[Status] [char](1) NOT NULL,
 CONSTRAINT [PK_Contact] PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Contact] ADD  CONSTRAINT [DF_Contact_Status]  DEFAULT ((1)) FOR [Status]
GO
`

# Rate

`USE [CashOut]
GO

ALTER TABLE [dbo].[Rate] DROP CONSTRAINT [DF_Rate_guid]
GO

/****** Object:  Table [dbo].[Rate]    Script Date: 4/15/2023 12:09:42 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[Rate]') AND type in (N'U'))
DROP TABLE [dbo].[Rate]
GO

/****** Object:  Table [dbo].[Rate]    Script Date: 4/15/2023 12:09:42 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Rate](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NULL,
	[Name] [nvarchar](50) NULL,
 CONSTRAINT [PK_Rate] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Rate] ADD  CONSTRAINT [DF_Rate_guid]  DEFAULT (newid()) FOR [guid]
GO
`

# RateRange

`USE [CashOut]
GO

ALTER TABLE [dbo].[RateRange] DROP CONSTRAINT [DF_RateRange_guid]
GO

/****** Object:  Table [dbo].[RateRange]    Script Date: 4/15/2023 12:10:12 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[RateRange]') AND type in (N'U'))
DROP TABLE [dbo].[RateRange]
GO

/****** Object:  Table [dbo].[RateRange]    Script Date: 4/15/2023 12:10:12 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[RateRange](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NULL,
	[RateId] [bigint] NOT NULL,
	[StartRange] [decimal](18, 0) NOT NULL,
	[EndRange] [decimal](18, 0) NOT NULL,
	[Fee] [decimal](18, 0) NOT NULL,
 CONSTRAINT [PK_RateRange] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[RateRange] ADD  CONSTRAINT [DF_RateRange_guid]  DEFAULT (newid()) FOR [guid]
GO
`

# System

`USE [CashOut]
GO

ALTER TABLE [dbo].[System] DROP CONSTRAINT [DF_System_Balance]
GO

ALTER TABLE [dbo].[System] DROP CONSTRAINT [DF_System_guid]
GO

/****** Object:  Table [dbo].[System]    Script Date: 4/15/2023 12:10:30 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[System]') AND type in (N'U'))
DROP TABLE [dbo].[System]
GO

/****** Object:  Table [dbo].[System]    Script Date: 4/15/2023 12:10:30 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[System](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NULL,
	[Name] [nvarchar](50) NULL,
	[Balance] [decimal](18, 0) NULL,
	[RateId] [bigint] NOT NULL,
 CONSTRAINT [PK_System] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[System] ADD  CONSTRAINT [DF_System_guid]  DEFAULT (newid()) FOR [guid]
GO

ALTER TABLE [dbo].[System] ADD  CONSTRAINT [DF_System_Balance]  DEFAULT ((0)) FOR [Balance]
GO
`

# Transaction
`USE [CashOut]
GO

ALTER TABLE [dbo].[Transaction] DROP CONSTRAINT [DF_Transaction_Status]
GO

ALTER TABLE [dbo].[Transaction] DROP CONSTRAINT [DF_Transaction_CreatedDate]
GO

ALTER TABLE [dbo].[Transaction] DROP CONSTRAINT [DF_Transaction_guid]
GO

/****** Object:  Table [dbo].[Transaction]    Script Date: 4/15/2023 12:11:13 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[Transaction]') AND type in (N'U'))
DROP TABLE [dbo].[Transaction]
GO

/****** Object:  Table [dbo].[Transaction]    Script Date: 4/15/2023 12:11:13 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Transaction](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NULL,
	[ContactId] [bigint] NOT NULL,
	[RateRangeId] [bigint] NOT NULL,
	[Reference] [nvarchar](80) NOT NULL,
	[Amount] [decimal](18, 0) NOT NULL,
	[CreatedDate] [datetime] NULL,
	[Status] [smallint] NULL,
 CONSTRAINT [PK_Transaction] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Transaction] ADD  CONSTRAINT [DF_Transaction_guid]  DEFAULT (newid()) FOR [guid]
GO

ALTER TABLE [dbo].[Transaction] ADD  CONSTRAINT [DF_Transaction_CreatedDate]  DEFAULT (getdate()) FOR [CreatedDate]
GO

ALTER TABLE [dbo].[Transaction] ADD  CONSTRAINT [DF_Transaction_Status]  DEFAULT ((0)) FOR [Status]
GO
`

# Wallet
`USE [CashOut]
GO

ALTER TABLE [dbo].[Wallet] DROP CONSTRAINT [DF_Wallet_Balance]
GO

ALTER TABLE [dbo].[Wallet] DROP CONSTRAINT [DF_Wallet_guid]
GO

/****** Object:  Table [dbo].[Wallet]    Script Date: 4/15/2023 12:11:28 AM ******/
IF  EXISTS (SELECT * FROM sys.objects WHERE object_id = OBJECT_ID(N'[dbo].[Wallet]') AND type in (N'U'))
DROP TABLE [dbo].[Wallet]
GO

/****** Object:  Table [dbo].[Wallet]    Script Date: 4/15/2023 12:11:28 AM ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Wallet](
	[Id] [bigint] IDENTITY(1,1) NOT NULL,
	[guid] [uniqueidentifier] NOT NULL,
	[ContactId] [bigint] NOT NULL,
	[Balance] [decimal](18, 0) NULL,
 CONSTRAINT [PK_Wallet] PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Wallet] ADD  CONSTRAINT [DF_Wallet_guid]  DEFAULT (newid()) FOR [guid]
GO

ALTER TABLE [dbo].[Wallet] ADD  CONSTRAINT [DF_Wallet_Balance]  DEFAULT ((0)) FOR [Balance]
GO
`

# INSERT DATA
`insert into [System]([Name], [Balance], [RateId]) VALUES('Test1', '10000', 1);

INSERT INTO [Rate]([Name]) Values('Standard');

INSERT INTO [RateRange](RateId, StartRange, EndRange, Fee) VALUES(1,1,500,20);`