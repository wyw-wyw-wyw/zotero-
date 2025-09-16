# zotero修改代码

## 1、批量修改日期和出版物

```javascript
var items = ZoteroPane.getSelectedItems();
//return items[8]//console.log('Selected Items:',items);
for(let item of items){
    item.setField("publicationTitle",'ECCV 2024');
    item.setField("date",'2024');
    //item,setField("itemType",'conferencePaper');item,setField("publicationTitle",'NIPS');
    await item.saveTx();//updatedItems
}
```

## 2、把ICLR全大写的文章名改成正常的

```javascript

// 把文章名字全大写变成正常的
var items = ZoteroPane.getSelectedItems();

// 按照文章正常标题改大小写
function convertToTitleCase(str) {
  return str.split(' ').map(word => {
    return word.charAt(0).toUpperCase() + word.slice(1).toLowerCase();
  }).join(' ');
}

for(let item of items){
    title = item.getField("title");
    item.setField("title",convertToTitleCase(title))
    await item.saveTx();//updatedItems
}

```

## 3、期刊改会议

```javascript

(async () => {
  const zoteroPane = Zotero.getActiveZoteroPane();
  const items = zoteroPane.getSelectedItems();
  if (!items || items.length === 0) return "请先在中间列表选中至少一个条目";

  const fromType = "journalArticle";   // 源类型的 internal key
  const toType   = "conferencePaper";  // 目标类型的 internal key

  const fromID = Zotero.ItemTypes.getID(fromType);
  const toID   = Zotero.ItemTypes.getID(toType);
  if (!toID) throw new Error("目标类型不存在: " + toType);

  let changed = 0, skipped = 0, errors = [];
  for (const item of items) {
    try {
      if (!item.isRegularItem()) { skipped++; continue; } // 跳过 attachment 等
      const isFrom = (item.itemType === fromType) || (item.itemTypeID === fromID);
      if (!isFrom) { skipped++; continue; }
      item.setType(toID);
      await item.saveTx(); // 保存改动
      changed++;
      Zotero.debug("已修改: " + item.getField("title"));
    } catch (e) {
      errors.push({id: item.id, title: item.getField("title"), err: e.message});
    }
  }
  return {changed, skipped, errors};
})();

```

