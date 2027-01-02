# Voice and wording

The wording rules and glossaries of each language in this pack. Loading and the file layout are in the
[README](../README.md).

A mark that is not part of the word (`:`, `*`, ` #`) stays outside the message when the plain word is the same message. A question keeps its `?` in the message, since Spanish needs `¿…?`. The screen or service appends the mark, as `localize("Status") + ": "`. A sentence used in more than one place uses one `${}` template; call sites share that placeholder text, with a local when the expression would otherwise differ. Do not fold a mark into the key when the marked form is a different word (`Check` / `Check #`, `Account` / `Account #`).

## Spanish (es)

Locale `es` is neutral international Spanish: Latin American words that Spain also understands.

| English | es |
| --- | --- |
| computer | computadora |
| file | archivo |
| mobile phone | celular |
| email | correo electrónico |
| password | contraseña |
| settings | configuración |
| save | guardar |
| default | predeterminado |
| household | hogar |
| child (of a household) | menor |
| who runs this server | quien administra este servidor |

Actions use the infinitive (Guardar, Cancelar). The `es` files do not use ordenador, fichero, móvil, vosotros, or voseo.

`EsRegional.xml` is a short overlay, not a second catalog:

- `es_ES`: fichero, móvil, and ajustes where the English is Settings. No label in this pass is Computer, so there is no ordenador row.
- `es_MX` has no rows of its own. archivo, celular, and configuración come from `es`.

These nine originals stay in `framework/data/CommonL10nData.xml` and are not repeated here: Add, Create, Delete, Description, Find, Name, Status, Type, Update.

A Spanish row is stored only when the text differs from the fallback: the original English, or the `default` template when one exists. A missing row returns that fallback. `es_MX` uses the `es` row.

Placeholders `${...}` and `{0}` `{1}` `{2}` `{3}` are copied unchanged. A `##` suffix stays on the key when its Spanish differs from the words before `##`. Strings longer than 255 characters cannot be keys.

## Simplified Chinese (zh)

Locale `zh` is Simplified Chinese, mainland UI wording, the same script as the `zh` rows in `CommonL10nData.xml`. There is no `zh_CN`, `zh_TW`, or `zh_HK` file. Traditional Chinese is a later catalog: a missing `zh_TW` row would fall back to Simplified `zh` before English.

The nine seed originals stay in `framework/data/CommonL10nData.xml` and are not repeated here.

A colon the screen appends to a label is half-width (`状态: `); a colon inside a translated message is full-width `：`.

Labels are short bare verbs (保存, 取消). Financial and GL account is 账户 (户, not 帐户). A login account is 账号. Shipment is 发货单. Party is 参与方. The token PO stays PO. Moqui, MR Moqui, Marble, and Mantle stay as written. `N/A` inside a template literal is 无.

| English | zh |
| --- | --- |
| Save | 保存 |
| Cancel | 取消 |
| Close | 关闭 |
| Submit | 提交 |
| Confirm | 确认 |
| Search | 搜索 |
| Edit | 编辑 |
| View | 查看 |
| Print | 打印 |
| Export | 导出 |
| Import | 导入 |
| New | 新建 |
| Copy | 复制 |
| Remove | 移除 |
| Settings | 设置 |
| File | 文件 |
| Email | 电子邮件 |
| Password | 密码 |
| User | 用户 |
| Username | 用户名 |
| Invoice | 发票 |
| Bill | 账单 |
| Order | 订单 |
| Purchase order | 采购订单 |
| Shipment | 发货单 |
| Party | 参与方 |
| Customer | 客户 |
| Supplier, Vendor | 供应商 |
| Employee | 员工 |
| Account (financial) | 账户 |
| Account (login) | 账号 |
| Accounting | 会计 |
| GL | 总账 |
| Payment | 付款 |
| Product | 产品 |
| Inventory | 库存 |
| Asset | 资产 |
| Facility | 设施 |
| Warehouse | 仓库 |
| Quantity | 数量 |
| Amount | 金额 |
| Price (unit) | 单价 |
| Active | 有效 |
| Cancelled | 已取消 |
| Completed | 已完成 |
| Approved | 已批准 |
| Pending | 待处理 |
| Draft | 草稿 |
| Mobile | 手机 |

Do not use 軟體, 資訊, 預設, 檔案, 設定, 網路, 程式 (程序 is the word; 方程式 may stay), 視窗, 螢幕, 滑鼠, 資料, or Cantonese 嘅 喺 唔 佢 咗 啲. Use 软件, 信息, 默认, 文件, 设置, 网络, 程序, 窗口, 屏幕, 鼠标, 数据.

A `zh` row is stored only when the text differs from the English original. The omitted originals are listed in `data/zh/unchanged-*.txt`, which the loader ignores. This pack follows the Spanish key set. A place name spelled the same in English and Spanish is a key all the same: it is listed in `data/es/unchanged-places.txt`, and has its own `zh` row, such as China, Hong Kong and Macao. Placeholders `${...}` and `{0}` `{1}` `{2}` `{3}` are copied unchanged, including a `{n,choice,...}` pattern. Natural-language words inside a `${}` string literal are translated (`'No Lot #'`, `'N/A'`) in the row of a message key only; the row of an English text keeps them, or the framework does not use it ([Strings-Left-In-English.md](Strings-Left-In-English.md#words-inside-an-expression)). A `##` inside a number pattern such as `#,##0.00` or `###-###` stays. The localized value is at most 255 characters.

### The town of mr-three in Chinese

The town, its houses, streets, places, the meeting rooms of its houses and its characters keep their English names, in a sentence too (`data/zh/unchanged-three.txt`): Millrace, Receiving barn, Quay Street, The Works, Tallystick. A space stands between such a name and Chinese. What stands in a room (Coat pegs, Cashier's slope) and the venues have Chinese names. An app is called as its own title is: 会计, 仓库, 人员; Insights and Smithy have none and stay.

| English | zh | sense |
| --- | --- | --- |
| Village | 村庄 | the app |
| Town | 小镇 | the place one walks in |
| House | 房屋 | |
| District | 街区 | |
| Visitor | 访客 | the stored row; from outside: 外部 |
| Staff | 员工 | |
| Front, front office (of a house) | 前厅 | open to everybody |
| Counter | 柜台 | the stored Counter is 计数器 |
| Station | 工位 | |
| Tally (shelf, hearth) | 统计 | where the reports are |
| Cashier (slope) | 出纳 | of the accounts, not 收银 of a shop |
| Scribe | 记录员 | never 书记, which is a rank |
| Books (of a station) | 册子 | |
| Blank slips | 空白单据 | forms for something new |
| Job board, slip | 派工板, 单子 | |
| Take (a case, a work order) | 接手 | |
| Handcart, pile | 手推车, 堆 | |
| Sign | 招牌 | the stored Sign is 签署 |
| Satchel | 挎包 | |
| Path (of the business), stop | 路径, 站 | |
| Guided walk | 导览 | |
| Figure | 人物形象 | |
| Look | 外观 | |
| Mod | 模组 | |
| Lot | 地块 | the stored Lot is 批次 |
| Venue | 会场 | |
| Talk | 交谈 | hearing who is near; a call is 通话 |
| Wave, nod, shrug, point | 挥手, 点头, 耸肩, 指向 | |
| Knock, ring | 敲门, 按铃 | |
| Viewer | 查看器 | |
| To scale | （按比例） | behind the word |
| Rack | 货架 | |
| Location (in racks) | 库位 | as the stored Locations |
| Section, level, position | 段, 层, 位 | |
| Arrangement (of pieces in a box) | 摆放方案 | |
| Readiness check | 就绪检查 | |
| Close check | 结账检查 | |

What waits for somebody is 待处理事项 as a whole; a sentence of a station says how many there are with the measure word of the thing (账单 and 订单 张, 案例 and 商机 个, 任务 and 检验 项, 收货 and 退货 笔, 报价 份). An open record is 未结, an open task or open work as such is 未完成. Materials of a work order are 物料. Another person met in the town is 对方, not 其.

## Boss apps

Commons, Comms, and Projects add these words. Use them for that sense wherever the English says so. Words already in the pack stay as stored: Party is Participante / 参与方, Work item is Elemento de trabajo / 工作项, Timesheet is Hoja de horas / 工时表, Milestone is Hito / 里程碑, Repository is Repositorio / 代码库, Task is Tarea / 任务, Request is Solicitud / 请求, Note is Nota / 备注, Notes is Notas / 备注, Contact is Contacto / 联系人, Chat is Conversación / 聊天, Comms is Comunicaciones / 通信, Inbox is Bandeja de entrada / 收件箱, Billable is Facturable / 可计费, Commit (a git commit) is Confirmación / 提交记录, Branch is Rama / 分支, and the verb Merge is Fusionar / 合并. Submit stays 提交. Wiki Space stays Espacio Wiki.

| English | es | zh |
| --- | --- | --- |
| Sprint | Iteración | 迭代 |
| Backlog | Pendientes | 待办 |
| Merge request | Solicitud de fusión | 合并请求 |
| Roadmap | Hoja de ruta | 路线图 |
| Allocation | Asignación | 分配 |
| Drive (a file drive) | Unidad | 网盘 |
| Commons (the app) | Área común | 共享 |
| Wiki page | Página wiki | 维基页面 |
| Epic | Épica | 史诗 |
| Unbilled | Sin facturar | 未开票 |

A shell command (`git clone`, `git fetch`, `git checkout`, `git push`) stays byte for byte. Moqui, MR Moqui, Marble, Mantle, and IronStone stay as written. CalDAV, CardDAV, WebDAV, DAVx⁵, and PO stay as written.

Products, Accounting, Warehouse, Manufacturing, Purchasing, and Customer Service add these senses. Words already stored stay as stored: Warehouse is Almacén / 仓库, Facility is Instalación / 设施, Bin is Cas / 货位, Pick is Surtir / 拣货, On hand is En existencia / 现有, Replenishment is Reposición / 补充, Standard cost is Costo estándar / 标准成本, Raw material is Materia prima / 原材料, Finished good is Bien terminado / 产成品, GL account is Cuenta contable / 总账账户, and Routing is Ruta / 工艺路线.

| English | es | zh |
| --- | --- | --- |
| Bill (supplier bill) | Factura recibida | 账单 |
| Post to the ledger | Contabilizar | 过账 |
| Bank or customer statement | Estado de cuenta | 对账单 |
| Financial statement | Estado financiero | 财务报表 |
| Journal entry | Asiento | 日记账分录 |
| Cost center | Centro de costo | 成本中心 |
| Exchange rate | Tipo de cambio | 汇率 |
| Cheque | Cheque | 支票 |
| Release a hold or a blanket order | Liberar | 发放 |
| Goods receipt | Recepción | 收货 |
| Cycle count | Conteo cíclico | 循环盘点 |
| Work order | Orden de trabajo | 工单 |
| Work center | Centro de trabajo | 工作中心 |
| Bill of materials | Lista de materiales | 物料清单 |
| Shop floor | Taller | 车间 |
| Scrap | Merma | 报废 |
| Variance | Variación | 差异 |
| Put away | Ubicar | 上架 |
| Work in process | Trabajo en proceso | 在制品 |
| Subcontract | Subcontrato | 外协 |
| Inspection | Inspección | 检验 |
| Customer-service case | Caso | 案例 |
| Landed cost | Costo en destino | 到岸成本 |
| Safety stock | Stock de seguridad | 安全库存 |
| Lead time | Plazo de entrega | 提前期 |
| Backorder | Pedido pendiente | 缺货订单 |

The single stored words Post (Publicar / 发布), Statement (Sentencia / 语句), and Release (Lanzamiento / 版本) keep those older senses; a work order's status Released is its own key, `Released##Production` (Liberado / 已发放, as in Manufacturing's sentences), so the shared Released of Projects' software releases, Commerce and Marketing keeps Lanzado / 已发布. The stored Book (Reservar / 预订) is the verb that books a room or equipment; the HEMP book in Dev AIDE is its own key, `Book##Hemp` (Libro / 书籍). A longer sentence in these apps uses the table. Payment application is aplicación / 核销. A financial account is Cuenta / 账户. PO, RFQ, ASN, BOM, WIP, MRP, OEE, SKU, RMA, UOM, GL, ATP, and NACHA stay as written when the English is the token. BOM spelled out is Lista de materiales / 物料清单.

## Media

HOME's Media, the uploads, the player, the viewer and the reader use these. A guest is named without gender (`Un invitado` in a rule; 对方 or 其 in Chinese), what a share gives is said with se, as it is for one person or a household (Se pueden guardar los archivos), and somebody's place in a book or a film is not a place on a map.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Library | biblioteca | 媒体库 | |
| Album (of photos), album (of music) | álbum | 相册, 专辑 | the music one is the key `Album##Music` |
| Folder, drive | carpeta, unidad | 文件夹, 网盘 | |
| Share | compartir | 共享 | giving access, everywhere. 分享 is only sending something on: to a chat room, a link |
| Shelf, bookshelf | estante | 书架 | |
| Playlist | lista de reproducción, short: lista | 播放列表 | |
| Song, artist | canción, artista | 歌曲, 艺术家 | |
| Film, series, episode, season | película, serie, episodio, temporada | 影片, 剧集, 集, 季 | |
| Place (where somebody is in a book or film) | lugar | 进度 | a place on a map is 地点 |
| Highlight, mark, bookmark, note | resaltado, marca, marcador, nota | 高亮, 标记, 书签, 备注 | in a book |
| Taken out (of a library) | retirado | 移出 | its file stays |
| Trash | papelera | 回收站 | the stored Trash of mail is 已删除 |
| Media helper | programa auxiliar de medios | 媒体辅助程序 | |
| Small picture | imagen pequeña | 小图片 | made by the server |
| Offer (a folder to a household) | ofrecer, oferta | 提供 | |
| Look for changes | buscar cambios | 查找更改 | in a folder |
| Trusted household | hogar de confianza | 受信任的家庭 | |
| By name (shared) | por nombre | 指名 | with one person |

Short words that have another sense elsewhere have keys of their own: `Book##Media` and `Books##Media` (the stored Book is Reservar / 预订, Books are address books), `Order##Sort`, `Day##Date`, `Camera##Photo`, `Length##Time`, `Track##Music`, `Places##Media`, `Room##Disk`, `Volume##Sound`, `Watch##Video`, `Trash##Files`; of the reader and the player `Read##Book`, `Contents##Book`, `Finished##Book`, `Where##Book`, `Words##Book`, `Go##Page`, `Fit##Page`, `Width##Fit`, `Color##Look`, `Medium##Spacing`, `Reading##Flow`, `At##Time`, `Position##Time`, `Next##Item`, `Previous##Item`, `On##Switch` and `Open##Verb`.

## Household chores

The chores of a household and the questions about them use these, on the pages too. They speak as people do at home; a refusal says what can be done.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Chore | quehacer | 家务, 一项家务 | never tarea / 任务, which is a task |
| Who arranges the chores | quien reparte los quehaceres | 安排家务的人 | not an organizer of the household: organizador / 组织者 |
| Who has the chore | quien tiene el quehacer | 负责这项家务的人 | |
| Turn, take turns | turno, por turnos | 轮到, 轮流 | |
| Swap | cambio de turno | 换人做 | somebody else does it this time; nothing is given in return |
| Look (before it counts as done) | revisión, revisar | 看一看, 来看 | not aprobar / 审批, nor the look of a thing: aspecto / 外观 |
| Ready to look at | Listo para revisar | 可以来看了 | |
| Looks good | Está bien | 没问题 | |
| One more thing | Falta una cosa | 还差一件事 | |
| I can't this time | Esta vez no puedo | 这次我做不了 | |
| Skip | omitir | 跳过 | |
| The next one, the one before | la siguiente vez, la vez anterior | 下一次, 上一次 | one time of a chore |
| Last done | última vez | 上次做完 | |
| Move to another day | mover a otro día | 移到另一天 | this time only |
| Give (a chore to somebody, this time) | dar | 交给 | |
| Help (with a chore) | ayudar, ayuda | 帮忙 | |
| Anyone can do it | lo puede hacer cualquiera | 谁都可以做 | |
| Away | ausente | 不在 | of a person, until a day; the stored Away is 离开 |
| Ideas | ideas | 点子 | the list of common chores |
| Cleaner | limpiador | 清洁剂 | one at a time, never two |
| Adult | adulto | 大人 | in a note for a chore that a child has |
| Bin | bote de basura | 垃圾桶 | the stored Bin is of a warehouse |

Who did or has a chore is said so that it fits every name: Lo hizo Ana, Lo omitió Ana, Esto ya lo tiene Ana; 是 Ana 做的. A list of names
stands behind a colon or at the end (Por turnos: Ana, Óscar y Lucía), so that one name and several read well. Days of the week stand behind a
colon in Spanish (Cada semana: lunes y jueves), as sábado and domingo would need a plural. A short word that
has another sense elsewhere has a key of its own with `##Chore`, as `Away##Chore` and `End##Chore`. What an idea says of cleaners, heat, power, gas,
alarms and ladders is translated for its exact meaning first: nothing is left out or softened.

## Home & Auto

A household's homes, rooms, belongings, boxes and vehicles use these.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Home & Auto | Casa y auto | 家居与汽车 | the app; the household is hogar / 家庭 |
| Home (a place) | casa | 家 | |
| Place | lugar | 地点 | a home, a room, a yard |
| Room (of a home) | cuarto | 房间 | sala / 客厅 is the living room; a chat room is sala / 聊天室 |
| Belonging | pertenencia | 物品 | one of them in a sentence or a count is cosa / 件物品 |
| Box | caja | 箱子 | a box with no name is Caja 3 / 3号箱子, with no space in Chinese, as a search matches it as it is typed |
| Maker | marca | 品牌 | |
| No longer ours | Ya no lo tenemos | 不再拥有 | sold, lost or given away: Se vendió, Se perdió, Se regaló, which fit every thing |
| Bring back (to the list) | devolver a la lista | 恢复 | the record, not the thing |
| Take back (what one added) | quitar | 撤回 | it is deleted |
| Close, open again (a place) | cerrar, abrir de nuevo | 关闭, 重新打开 | it is no longer used |
| Turn off (water, power) | cortar | 关 | |
| Repairs and care | reparaciones y mantenimiento | 维修和保养 | |
| Repair | reparación | 维修 | |
| Report (that something is broken) | avisar, dar aviso | 上报 | not reportar, nor 报告, which is a written report |
| Who has the repair | quien la tiene: Lo tiene Ana | 由 Ana 负责 | |
| Drop (a repair) | descartar | 放弃 | it will not be done; its record stays, so never eliminar / 删除. `Drop it##Repair` |
| Service done | mantenimiento hecho | 已做的保养 | care that is over when it is written down |
| Not working properly | no funciona bien | 不能正常使用 | it still can be used in part |
| Vehicle | vehículo | 车辆 | a car, a bicycle, a trailer or a boat |
| Meter | medidor | 仪表 | it counts kilometers, miles or hours, so never cuentakilómetros / 里程表 |
| Reading (of a meter) | lectura; what it reads is ¿Cuánto marca? | 读数 | |
| Set back (a meter) | se reinició | 已重置 | |
| Fuel | combustible | 燃料; filling up is 加油 | |
| Charge (a battery) | carga | 充电; how full it is is 电量 | `Charging##Vehicle`, `to ${after}##Charge` |
| What it uses | consumo | 能耗 | of fuel or of electricity |
| Paper (of a vehicle) | documento | 证件 | a registration, an inspection, an insurance; not a file, which is archivo / 文件 |
| A paper ends | vence, venció; hasta su último día | 到期, 已过期 | |
| End (a paper that is given up) | dar por terminado | 停用 | it stays in the list: `End##Paper` |
| Renew (a paper) | renovar | 续期 | `Renew##Paper`, as 续订 is of a subscription |
| Registration, inspection (kinds of a paper) | registro, inspección | 登记证, 年检 | by record in Chinese (`LocalizedEntityField`), as the words are of an account and of goods elsewhere |

What happened to a thing is said with se, as its name may be of either gender: Se agregó Silla, Silla se movió de Cocina a Patio. In Chinese
the name of a thing stands in “ ”, and that of a place does not. Keys of their own end in `##Belonging`, `##Place`, `##Box`,
`##Repair`, `##Vehicle` or `##Paper`.

## Later BOSS apps and PASS

The neutral catalog `File` row is Archivo / 文件. Fichero is only the `es_ES` overlay in `EsRegional.xml`. Dashboard is Panel de control / 仪表板, never Tablero. Board is Tablero / 看板. Pipeline is Canal / 管道, not 流水线. Do not add a second row for `of` (de /) or `in` (en / 属于). Constitution is Constitución / 宪章, except the title of the agents' rules document itself, which is 共同准则 (rules people share, not a legal charter; mr-moqui's `Constitution.json`, kept Dec 2, 2026, LLM-A2A-Assist2 AS32). The accounting workbench subtitle Receipts, the Incoming, Outgoing, and Transfer chips, and Check as an output stay English. Catalog Check is the verb Comprobar / 检查. Inventory receipt is Recepción / 收货. Payment receipt is Recibo / 收据. A quote-response acknowledgement is acuse / 回执.

Where two batches named the same original, the row already stored wins.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Lead | prospecto | 线索 | a sales lead |
| Opportunity | oportunidad | 商机 | |
| Deal | negocio | 交易 | a lead or an opportunity |
| Sales account | cuenta | 客户账户 | the customer record, not a login or a GL account |
| Quota | cuota | 指标 | |
| Attainment | cumplimiento | 达成 | result against the quota |
| Won / Lost | ganado / perdido | 已赢 / 丢单 | a deal outcome; Lost is not missing stock |
| Qualify | calificar | 认定 | turn a lead into an opportunity |
| Hard bounce | Rebote permanente | 硬退信 | the stored row; a permanent mail failure |
| Waitlist | Lista de espera | 等候名单 | the stored row |
| Attendee | Asistente | 出席者 | the stored row |
| Ticket | Entrada | 门票 | an event ticket |
| Checkout | Finalizar compra | 结账 | the stored shop key |
| Product review | reseña | 评价 | a buyer's review; stored Reviews stays Revisiones / 审阅 |
| Delivery (stored) | Entrega | 投递 | the tools row; shop sentences use 配送 on a longer key |
| Shipping cost | Gastos de envío | 运费 | the cart charge; stored Shipping stays Envío / 发货 |
| State (of a record) | Estado | 状态 | the stored State row; an address's is State or region, State or province or State/Province, 州 |
| Renewal state | Estado | 状态 | a subscription column |
| Amount due now | A pagar ahora | 现在应付 | checkout money; stored Due now stays Vence ahora / 现在到期 |
| Leave (time off) | permiso | 休假 | not Salir / 离开 |
| Payslip | recibo de nómina | 工资单 | |
| Gross / net pay | bruto / neto | 应发 / 实发 | |
| Person who reports | subordinado | 下属 | a reporting line; a document report stays informe / 报表 |
| Work order (maintenance) | Orden de trabajo | 工单 | |
| Outage | Parada | 停运 | not the catalog Downtime row |
| Issue (to a work order) | Entregar | 发料 | stock issued to maintenance; catalog Issue stays Problema / 问题 |
| App gate | Accesos a las aplicaciones | 应用访问权限 | |
| Forum post (noun) | publicación | 帖子 | the verb Post stays Publicar / 发布 |
| Moderation report | denuncia | 举报 | not a document informe / 报表 |
| Handle | alias | 账号名 | the public forum name |
| Bookmark | marcador | 书签 | a saved post |
| Write in | Escribir en | 编写方式 | the stored row |
| Rich text | Texto enriquecido | 富文本 | the stored row |
| Fork | bifurcación | 派生 | a git fork |
| Merge request | Solicitud de fusión | 合并请求 | |
| Operator (person) | operador | 操作者 | Smithy; a forum mail operator is 操作员; catalog Operator stays 运算符 |
| Recovery code (of a second factor) | código de recuperación | 恢复码 | also where the English says only code; 验证码 is the code of the authenticator app or of a message |
| Time entry | registro de tiempo | 工时录入 | not entrada de tiempo / 工时条目 |
| Event registration | registro | 报名 | not the account-registration row 注册 |

Shop delivery sentences use Forma de entrega / 配送方式, Costo de entrega / 配送费, and Envíos de la orden / 订单发货. Do not add a second Delivery or Shipments row. A shop purchase in a new sentence is compra / 购买, not the procurement row 采购. A card ending is terminada en / 尾号. A subscription term is plazo / 期限. A rating star is estrella / 星. PASS theme phrases live in `theme/starter/locales/<locale>.json`, not in LocalizedMessage. `reviews.ofFive` is `de 5` / `（满分 5）`. Reaction keys and forum option keys stay English. Git commands stay byte for byte.

## IronStone THREE

The town Millrace, its districts, streets, houses, rooms to meet in and characters are trade names and stay English in every sentence: Counting house, Quay Street, Grok. What stands in a house is translated, as it says what it is for (Mostrador de cotizaciones). So are the generic words of a sentence: the square is la plaza, the gate la puerta. A house's name takes no article: En Counting house.

| English | es | sense |
| --- | --- | --- |
| Village, town | pueblo | |
| District | distrito | of the town |
| Station (of a room) | puesto | a piece of furniture that leads to pages |
| Front / back (of a house) | frente / parte de atrás | behind the glass is detrás del vidrio |
| Counter | mostrador | the stored Counter is Contador |
| Job board | tablero de trabajos | |
| Slip | papeleta | |
| Satchel | morral | what a person carries records in |
| Handcart | carretilla | in the street, with what waits |
| Pile | pila | small, usual or high: pequeña, habitual, alta |
| Sign | letrero | a number of a dashboard at a place |
| Lot (of the town) | parcela | the stored Lot is of stock |
| Look | aspecto | of the town, or of a person |
| Mod | mod | plural mods |
| Venue | recinto | a place to meet in that is not of the town |
| Path, guided walk | ruta, recorrido guiado | of the business through the town |
| Stop | parada | of a path |
| Knock, ring | llamar a la puerta, tocar la campana | |
| Rack | estantería | |
| Viewer | visor | a picture to scale |
| Reading | lectura | a number read for a station or a door |
| Readiness check | comprobación de preparación | |
| Person from outside | persona de fuera | an outside account is a cuenta externa |
| Acknowledge (a purchase order) | acuse, acusar recibo | sin acuse, as in Purchasing; not confirmar |
| Walk with (a person) | acompañarle | |
| Holiday (of a person) | día festivo | the stored word; not feriado |
| Speaking order | turnos de palabra | |

A word of the town that has another sense elsewhere has a key of its own in mr-three, as `Map##Town` (Mapa / 地图; the stored Map is of data) or `Stop##TownPath` (Parada / 站; the stored Stop is what a button does). `##Town` is the suffix; `##TownPath`, `##TownStep` and `##TownWalk` tell two senses in the town apart. Every such key has a row in each language, though the word before the `##` may read the same: a language without the row shows that word's. The marks between the phrases of a sentence that the code puts together are keys too: `, ##Town`, `. ##Town` and, at the end, `.##Town` (，and 。 in Chinese; the same as in English in Spanish).

People are addressed without gender: le ve, puede oírle, su nombre, for a man and a woman alike. A desk named after who works at it is named after the work: Escritorio de curaduría, Escritorio de dirección del taller.

What waits is said as its page says it, not word for word: "1 item waits to be put away" is Hay 1 artículo por ubicar, "No inspection is open" No hay ninguna inspección abierta, and what is a person's own is Tiene 2 facturas abiertas. Esperar stays where someone is awaited: espera su aprobación, espera respuesta.

## Spreadsheets and files

CalcGrid's page and sheet, and the files that other apps open or import, use these. CalcGrid stays as written in a sentence; its stored title is Cuadrícula de cálculo / 计算网格.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Spreadsheet | hoja de cálculo | 电子表格 | |
| Workbook | libro | 工作簿 | the file |
| Sheet | hoja | 工作表 | a sheet of a workbook; the open spreadsheet as a whole is 表格 |
| Data sheet | hoja de datos | 数据工作表 | filled from the database |
| Range (of cells) | rango | 区域 | the stored Range stays 范围 |
| Access profile | perfil de acceso | 访问配置文件 | |
| Conditional format | formato condicional | 条件格式 | |
| Board (to draw on) | pizarra | 白板 | not the stored Board, Tablero / 看板 |
| Left out (of a file read) | omitido | 略去 | |

A short word with another sense elsewhere has a key of its own, as `Bar##Calc` (Barra / 数据条; the stored Bar is the pressure unit) and `Open##Verb` (Abrir / 打开; the stored Open is the status). `Add##Calc` (添加; the stored Add is 新建) also adds a file to a board, and `Pages##Pdf` (页码; the stored Pages is 页面) asks for page numbers of a PDF.

## Dev AIDE's designs, lanes and flows

The designs of a component (its `hemp/` set), the lists shown as lanes and the flow maps use these. Dev AIDE's book has its own Chinese terms in its `TRANSLATION.md`; they agree, except that a board is 画板 in the book and 白板 on screens.

| English | es | zh | sense |
| --- | --- | --- | --- |
| Process story | historia del proceso | 流程故事 | |
| Detailed story | historia detallada | 详细故事 | |
| Activity (of a story) | actividad | 活动 | |
| Screen outline | esquema de pantalla | 屏幕纲要 | short: Esquemas / 纲要 |
| Graphic design | diseño gráfico | 图形设计 | |
| Mockup | maqueta | 效果图 | |
| Style rule | regla de estilo | 风格规则 | |
| Deployment and migration plan | plan de despliegue y migración | 部署与迁移计划 | |
| Migration item | elemento de migración | 迁移项 | |
| Cut-over step | paso del cambio de sistema | 切换步骤 | |
| Changed since | Cambiado desde entonces | 此后有更改 | what a link's activity says |
| Still fits | Aún encaja | 仍然适用 | confirms such a link |
| Reword | reformular | 改写 | |
| Lane | carril | 泳道 | |
| Step (of a flow) | paso | 步骤 | |
| Arrow | flecha | 箭头 | |
| Flow map | mapa de flujo | 流程图 | Insights; the short Map in its sentences is mapa / 流程图 too |
| Status flow | flujo de estados | 状态流 | |
| First status | primer estado | 起始状态 | |
| Transition (of a status flow) | transición | 转换 | Projects and Customer Service call it a move: movimiento / 流转 |
| Ask to confirm (a subscription) | pedir confirmación | 请其确认 | a mailing list's message |
| Hand over, hand on | traspasar | 移交 | what a leaver owns |
| Held for review | Retenido para revisión | 待审核 | |
| Review (of a count) | revisar | 复核 | a review of posts or approvals is 审核 |
