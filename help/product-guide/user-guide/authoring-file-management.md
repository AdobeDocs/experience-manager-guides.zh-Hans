---
title: 管理文件和文件夹
description: 了解如何在AEM Guides中管理文件和文件夹。 复制和粘贴、拖放、删除、批量移动文件和文件夹以及搜索DITA内容。
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# 管理文件和文件夹 {#id2116G0L08XA}

本节介绍Adobe Experience Manager Guides如何处理基本文件操作，例如复制、粘贴、拖放和删除文件。 可能会出现以下情况：

## 复制并粘贴文件

**如果文件具有人类可读的文件名**

- *如果目标文件夹中不存在同名文件*：将创建文件的新副本并为其分配UUID。 此处，文件名与原始文件名相同。
- *如果目标文件夹中已存在同名文件*：将创建带有后缀\（如filename0.extension\）的文件的新副本。 UUID也会分配给新创建的文件。


**如果文件名基于UUID模式**

- *如果目标文件夹中不存在同名文件*：已创建文件的新副本，并在新位置为其分配了新的UUID。 此处，文件名与UUID相同。
- *如果目标文件夹中已存在同名文件*：创建了文件的新副本，并且还为其分配了新的UUID。 文件名与UUID相同。

## 复制并粘贴文件夹

**在同一位置复制并粘贴文件夹**

- *该文件夹的文件具有易于用户识别的文件名*：已创建带有后缀\（如foldername0\）的文件夹的新副本。 新的UUID也会分配给文件夹中的文件。 但是，文件名没有变化。

- *该文件夹的文件名基于UUID模式*：创建了一个带有后缀\（如foldername0\）的文件夹新副本。 新的UUID也会分配给新文件夹中的所有文件。 文件名也会更改；文件名与新的UUID相同。


**在不同位置复制并粘贴文件夹**

- *该文件夹的文件具有人类可读的文件名*：创建了该文件夹的新副本，并且还为该文件夹中位于新位置的所有文件分配了新的UUID。 此处，文件夹或文件名没有变化。

- *该文件夹的文件名基于UUID模式*：创建了该文件夹的新副本，其名称与原始文件夹相同。 新的UUID也会分配给新文件夹中的所有文件。 文件名也会更改；文件名与新的UUID相同。

**成功消息和通知**

Assets UI中文件夹的复制粘贴操作在后台异步运行，允许您在系统处理请求时继续工作。 此时会显示一个弹出消息，指示进程已启动。

![](images/copy-folders-success-popup.png){width="350"}

操作完成后，将触发成功或失败通知，以指示操作是成功还是失败。

![](images/copy-folders-success-notification.png){width="650"}


## 拖放文件

**使用人类可读的文件名拖放**

- *在同一位置拖放*：为您提供了&#x200B;**覆盖现有文件\(s\)**&#x200B;和&#x200B;**保留两个文件\(s\)**&#x200B;的选项。

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  如果选择&#x200B;**覆盖现有文件\(s\)**&#x200B;选项，则要上传的文件将替换原始位置现有文件的当前工作版本。 不会创建或更改UUID。

  如果选择&#x200B;**Keep Both File\(s\)**&#x200B;选项，则会创建带有后缀\（如filename0.extension\）的新文件副本。 新的UUID也会分配给新复制的文件。

  >[!NOTE]
  >
  ><i>注意：将为上传的文件创建新版本。</i> 当管理员启用&#x200B;**为上载的文件创建新版本(create.ver.new.content)**&#x200B;功能时，将显示消息。 启用此功能后，将为上传的文件创建新版本。 有关详细信息，请查看版本管理文章中的[为上载的文件创建新版本](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file)部分。


  如果某个文件已由其他用户签出以进行编辑，并且您尝试上载和覆盖现有文件，则该文件将失败并显示错误。

  >[!NOTE]
  >
  >管理员必须禁用&#x200B;**在上传时覆盖签出的文件**&#x200B;功能。 如果启用了此功能，则可以覆盖签出的文件。 如果未启用该功能，则阻止覆盖已签出的文件。 有关更多详细信息，请参阅版本管理文章中的[在上传时覆盖签出文件](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload)部分。


- *在不同位置拖放文件*：已创建文件的新副本，并在新位置为其分配了新的UUID。 此处，文件名与原始文件名相同。


**根据UUID模式使用文件名拖放**

*在同一位置拖放文件*：为您提供了&#x200B;**覆盖现有文件\(s\)**&#x200B;的选项。

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

当文件被覆盖时，文件名或其UUID不会发生更改。

><i>注意：将为上传的文件创建新版本。</i> 当管理员启用&#x200B;**为上载的文件创建新版本(create.ver.new.content)**&#x200B;功能时，将显示消息。 启用此功能后，将为上传的文件创建新版本。 有关详细信息，请查看版本管理文章中的[为上载的文件创建新版本](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file)部分。


*在不同的位置拖放文件*：为您提供了&#x200B;**覆盖现有文件\(s\)**&#x200B;和&#x200B;**将文件移动到新位置\(s\)的选项**。

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

如果选择&#x200B;**覆盖现有文件\(s\)**&#x200B;选项，则要上传的文件将替换原始位置的现有文件。 不会创建或更改UUID。

如果选择&#x200B;**将文件移动到新位置**&#x200B;选项，则现有文件将被移动到当前位置，然后上载的文件将覆盖现有文件。 将文件移动到新位置不会中断来自或指向文件的任何现有引用。

><i>注意：将为上传的文件创建新版本。</i> 当管理员启用&#x200B;**为上载的文件创建新版本(create.ver.new.content)**&#x200B;功能时，将显示消息。 启用此功能后，将为上传的文件创建新版本。 有关详细信息，请查看版本管理文章中的[为上载的文件创建新版本](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file)部分。

## 批量移动文件 {#move-files-bulk}

Experience Manager Guides附带了批量移动工具，可帮助管理员将包含大量文件的文件夹从一个位置移动到另一个位置。 此工具可以轻松地将一个或多个文件夹中的文件移到Adobe Experience Manager存储库的其他文件夹中。 此工具的主要功能之一是，它不仅可以移动大量文件，还可以维护对要移动文件的引用和来自要移动文件的引用。 您可以调整可以批量移动的文件数量，而不会妨碍创作和发布任务。

>[!NOTE]
>
> “批量移动工具”仅在文件夹级别起作用。 如果要移动单个主题或映射文件，请使用Adobe Experience Manager Assets UI中的常规移动工具。

以下是批量移动工具提供的一些功能：

- 您可以调整每个批次中要处理的文件数。 在获得系统可轻松处理的最佳号码之前，可能需要运行一些测试。
- 创作和发布服务运行平稳，不会中断移动操作。
- 在后续\（运行\）批处理之间的时间间隔内有完全控制权。 此时间间隔可确保后处理操作在启动下一批文件之前完成。

- 自动处理同名文件夹。 此功能可确保即使移动了具有相同名称的文件夹，也不会覆盖这些文件夹。

- 自动处理对要移动文件的引用和从中进行的引用。


在运行批处理之前，必须考虑以下几点：

- 如果计划移动当前审阅的主题，则必须先关闭所有此类主题的审阅过程，然后再移动它们。 不关闭审阅任务将中断审阅进程。
- 在任何时候，您都只能在系统上运行单个批量移动操作。 这可确保正确处理对正在移动的主题的引用以及从主题进行的引用。


要批量移动文件，请执行以下步骤：

1. Select顶部的Adobe Experience Manager徽标，然后选择&#x200B;**工具**。
1. 工具列表中的Select **指南**。
1. Select **批量移动工具**&#x200B;拼贴。
1. 此时会根据您的设置显示“批量移动工具”页面。 在&#x200B;**批量移动工具**&#x200B;页面上提供以下详细信息：

   <details>

   <summary> Cloud Services和基于On-premise UUID的文件系统 </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > 选择 <img src="images/info-icon.svg" width="25">位于任何字段附近，以查看有关它的更多详细信息。


   - **向重复的文件夹添加后缀**：如果移动的是同名的文件夹，则必须选择此选项。 例如，在上一个屏幕快照中，**Source路径**&#x200B;包含要移动的文件夹的名称。 名为topic的文件夹存在于两个不同的位置 — test-A和test-B。选择此选项后，文件夹将成功移动。 第一个移动的文件夹将命名为topic ，第二个文件夹将命名为topic0。 移动操作将序列中的后缀\（0、1、2等）添加到具有相同名称的文件夹中。

     如果您正在移动同名文件夹而没有选择此选项，则该操作将中止，并出现一则消息。

   - **Source path\(s\)**：指定要移动的文件夹的位置。

     - Select **浏览文件夹**  <img src="images/browse-folder-icon.svg" width="25">以打开&#x200B;**Select路径**&#x200B;对话框。 Select要移动的文件夹，然后选择&#x200B;**Select**&#x200B;以完成该过程。 您可以选择位于路径浏览器中不同位置的多个文件夹。 所选文件夹的路径将保留，允许您在重新打开对话框时轻松查看或修改它们。

     - 您还可以键入或复制并粘贴源位置。 按Enter将文件夹添加到列表。

       选定的文件夹将与其路径一起列出。 将鼠标悬停在文件夹标记上可查看完整路径。
     - 您还可以通过选择&#x200B;**删除**&#x200B;来删除任何文件夹 文件夹附近的<img src="images/remove-folder.svg" width="25">。


   - **目标路径**：指定要移动源文件夹的位置。

     - Select **浏览文件夹** <img src="images/browse-folder-icon.svg" width="25">打开浏览文件对话框。 要将源文件夹移动到的位置Select。 并选择Select以完成该过程。
     - 您还可以键入或复制并粘贴目标路径。

     所选文件夹与其路径一起显示在文本框中。


   - Select **批量移动**。

     系统开始将文件从源位置移动到目标位置。 移动过程完成后，页面右侧会显示移动过程的摘要。

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> 不基于UUID的内部部署文件系统 </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > 选择 <img src="images/info-icon.svg" width="25">位于任何字段附近，以查看有关它的更多详细信息。

   - **批次大小**：指定单个批次中要移动的文件数。 默认值为50个文件。
   - **睡眠间隔（秒）**：指定进程在启动下一个批次之前等待的时间（秒）。 在此休眠时间间隔内，系统会修复对移动文件的引用和来自移动文件的引用。 默认睡眠间隔为60秒。


   - **向重复的文件夹添加后缀**：如果移动的是同名的文件夹，则必须选择此选项。 例如，在上一个屏幕快照中，**Source路径**&#x200B;包含要移动的文件夹的名称。 名为topic的文件夹存在于两个不同的位置 — test-A和test-B。选择此选项后，文件夹将成功移动。 第一个移动的文件夹将命名为topic ，第二个文件夹将命名为topic0。 移动操作将序列中的后缀\（0、1、2等）添加到具有相同名称的文件夹中。

     如果您正在移动同名文件夹而没有选择此选项，则该操作将中止，并出现一则消息。

   - **更新已签出文件的引用**：如果您正在移动包含已签出文件的文件夹，则建议选择此选项。 如果选择此选项，则所有已检出的文件都将保存并以新修订版本检入。 然后，此新修订版本会被移动到目标位置。

     如果未选择此选项，则签出文件将以相同的签出状态移动到目标文件夹。 但是，在此移动过程中可能会丢失一些数据。


   - **Source path\(s\)**：指定要移动的文件夹的位置。

     - Select **浏览文件夹**  <img src="images/browse-folder-icon.svg" width="25">以打开&#x200B;**Select路径**&#x200B;对话框。 Select要移动的文件夹，然后选择&#x200B;**Select**&#x200B;以完成该过程。 您可以选择位于路径浏览器中不同位置的多个文件夹。 所选文件夹的路径将保留，允许您在重新打开对话框时轻松查看或修改它们。

     - 您还可以键入或复制并粘贴源位置。 按Enter将文件夹添加到列表。

       选定的文件夹将与其路径一起列出。 将鼠标悬停在文件夹标记上可查看完整路径。
     - 您还可以通过选择&#x200B;**删除**&#x200B;来删除任何文件夹 文件夹附近的<img src="images/remove-folder.svg" width="25">。


   - **目标路径**：指定要移动源文件夹的位置。

     - Select **浏览文件夹** <img src="images/browse-folder-icon.svg" width="25">打开浏览文件对话框。 要将源文件夹移动到的位置Select。 并选择Select以完成该过程。
     - 您还可以键入或复制并粘贴目标路径。

       所选文件夹与其路径一起显示在文本框中。

   - Select **批量移动**。

     系统开始将文件从源位置移动到目标位置。 移动过程完成后，页面右侧会显示移动过程的摘要。
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## 搜索DITA内容

默认情况下，Adobe Experience Manager不识别DITA内容，因此，它不提供任何机制来搜索其存储库中的DITA内容。 Experience Manager Guides在Adobe Experience Manager之上添加了一个层，从而使Adobe Experience Manager能够理解和处理DITA内容。 Experience Manager Guides中的搜索DITA内容功能允许您在Adobe Experience Manager存储库中搜索DITA内容。

>[!NOTE]
>
>您的系统管理员可以配置&#x200B;**DITA元素**&#x200B;搜索组件，然后您可以从Adobe Experience Manager Assets UI使用该功能。 有关更多详细信息视图，请参阅安装和配置Adobe Experience Manager Guides as a Cloud Service中的&#x200B;*在Assets UI中添加DITA元素搜索组件*&#x200B;部分。

使用搜索功能，您可以：

- 基于元素值搜索DITA内容；例如，`author`= xml
- 基于属性值搜索DITA内容；例如，`@platform`=窗口
- 使用DITA元素和属性值的组合；例如，`author`= xml `AND` `@platform`= windows

执行以下步骤以搜索Adobe Experience Manager存储库中的DITA内容：

1. 打开Assets UI。

1. 在左边栏中，选择&#x200B;**筛选器**。

   ![](images/left-rail-filter.png){width="450" align="center"}

   内容筛选选项显示在左边栏中。 您还会找到用于筛选DITA内容的筛选选项 — DITA元素。

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\（可选\）*&#x200B;在&#x200B;**Select搜索目录**&#x200B;字段中，浏览要搜索的位置。

1. 在&#x200B;**DITA元素**&#x200B;筛选器中，提供&#x200B;**元素名称**、**属性**&#x200B;以及要搜索的值。 例如，要搜索具有`author`元素（属于`@type`创建者）的文档，您需要提供如下屏幕快照中所示的信息：

   ![](images/search-params.png){width="650" align="center"}

   在&#x200B;**DITA元素**&#x200B;筛选器中输入的搜索条件显示在搜索栏的顶部。 与搜索条件匹配的文件显示在&#x200B;**搜索结果**&#x200B;区域。

   指定搜索条件时，请考虑以下几点：

   - 要搜索确切的短语，请在`"`短语搜索`"`引号内的“值”字段中输入该短语。
   - 最多可添加3个DITA元素搜索条件。
   - 如果指定多个搜索条件，则将使用AND逻辑组合所有这些搜索条件。
   - 不能在搜索条件中使用通配符。 例如，要搜索值为Windows的平台\(attribute\)，不能指定\*form或Windo？

**搜索中的签出状态筛选器**

除了DITA元素过滤器之外，Experience Manager Guides还允许您根据内容的签出状态搜索内容。 当您想要快速过滤掉当前由您签出的文件并想要将它们签回时，这非常有用。

执行以下步骤以根据文件的签出状态搜索文件：

1. 打开Assets UI。

1. 左边栏中的Select **筛选器**。
1. 在搜索栏中输入搜索关键词。
1. 从左边栏应用所需的过滤器。

   例如，您可以应用&#x200B;**签出状态**&#x200B;筛选器来显示已签出或签入的主题。 通过从“检出者”列表中选择用户或组，可以进一步细化此列表。

   将显示搜索结果。


## 删除文件

从Adobe Experience Manager存储库中删除文件是一项受限制的功能，由您的系统管理员控制。 根据配置，如果文件满足以下条件，则可能会限制删除文件：

- 已签出
- 具有传入或传出引用

只有属于特定用户组，并且拥有删除文件的权限时，才能删除文件。

>[!NOTE]
>
> 有关文件管理配置的更多详细信息，请参阅“安装和配置Adobe Experience Manager Guides as a Cloud Service”中的&#x200B;*阻止删除已签出的文件*&#x200B;和&#x200B;*阻止删除引用的文件*&#x200B;部分。

如果管理员已授予所有用户文件删除权限，则在删除包含引用的文件时，将显示以下消息：

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

在此方案中，您可以强制删除文件，而不从文件中删除传入或传出引用。

如果为特定用户组提供了删除权限，则也会为属于该组的用户显示上述消息。 但是，对于其他用户，会显示以下消息：

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

在此方案中，在删除所有传入和传出引用之前，不允许用户删除文件。

## 使用介质和其他非DITA文件

非DITA文件（如图像、多媒体文件、ZIP文件、PDF和DOCX文件）是内容的组成部分。 在上传和管理内容时，您可能还需要参考这些文件的先前版本。

Adobe Experience Manager Guides允许您预览非DITA文件、查看其版本历史记录和管理版本标签。 您可以使用版本标签来标识用于内容发布和基线管理的特定文件版本。

您可以通过Assets UI或直接从编辑器管理非DITA文件的版本。

### 使用编辑器

可直接在编辑器中打开非DITA文件以预览其内容并管理其版本，而无需导航到Assets UI。

>[!NOTE]
>
> 非DITA文件（如图像、多媒体文件、ZIP文件、PDF和DOCX文件）在编辑器中以不可编辑模式打开。 您可以查看其版本并管理版本标签，但无法直接从编辑器中修改其内容。


执行以下步骤可查看和管理非DITA文件的版本历史记录和标签：

1. 打开&#x200B;**编辑器**&#x200B;并在资源管理器中导航到所需的非DITA文件。
2. 双击文件以在编辑器中将其打开。

   文件将在新选项卡中打开并显示其预览。

   >[!NOTE]
   >
   > 对于无法呈现的文件，编辑器中会显示可用的缩略图或呈现版本。 如果预览不可用，则会显示相应的占位符消息。

   所选文件的当前版本信息显示在[工具栏](./web-editor-toolbar.md)中。

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. 从工具栏中Select **菜单**&#x200B;下拉菜单，然后选择以下选项之一：

   - **版本历史记录**：打开“版本历史记录”对话框，您可以在其中查看文件的可用版本及其关联的标签和注释。 您可以比较版本并还原到早期版本。

   - **版本标签**：打开“版本标签”对话框，您可以从下拉列表中选择版本并查看其关联标签。 您可以使用可用选项添加或更新版本标签。 该对话框还会显示所选文件版本的预览（如果可用）。

   有关详细信息，请在编辑器[&#128279;](./web-editor-toolbar.md#menu-dropdown)的工具栏中查看“版本历史记录”和“版本标签”部分。

4. 对版本标签进行所需的更改或查看版本信息。

### 使用Assets UI

执行以下步骤以查看非DITA文件的版本历史记录：

1. 在&#x200B;**Assets UI**&#x200B;中访问文件。
1. Select要查看其版本历史记录的文件。
1. 在左边栏中，选择&#x200B;**版本历史记录**&#x200B;并选择版本。
1. 您还可以在“版本历史记录”下查看不同版本的缩略图。

   例如，图像文件可用的版本管理选项显示如下：

   ![](images/media-version-history-icon.png){align="center"}

   同样，PDF文件的版本管理选项显示如下：

   ![](images/pdf-version-management.png){align="center"}

1. 从列出的版本中，选择要用作基本版本的版本，然后选择&#x200B;**预览版本**。 所选版本的预览将显示在“版本预览”窗口中。

   ![](images/media-version-preview.png){width="650" align="center"}

您还可以从“版本历史记录”面板管理文件的版本标签。





**父主题：**&#x200B;[&#x200B;管理内容](authoring.md)
