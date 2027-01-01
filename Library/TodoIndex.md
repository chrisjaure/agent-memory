```space-lua
function todoGroupedList(status)
  local rows = query[[from p = index.pages("todo") select {name = p.name, status = p.status, parent = p.parent, opened = p.opened}]]
  -- resolved is fetched separately: selecting it together with the sparse parent field drops parent (observed in this SilverBullet version)
  local dateRows = query[[from p = index.pages("todo") select {name = p.name, resolved = p.resolved}]]
  local resolvedBy = {}
  for i = 1, #dateRows do resolvedBy[dateRows[i].name] = dateRows[i].resolved end
  for i = 1, #rows do rows[i].resolved = resolvedBy[rows[i].name] end
  local function parentName(raw)
    if raw == nil then return nil end
    local s = tostring(raw)
    if string.sub(s, 1, 2) == "[[" and string.sub(s, -2) == "]]" then
      return string.sub(s, 3, -3)
    end
    return s
  end
  local function baseName(name)
    for i = #name, 1, -1 do
      if string.sub(name, i, i) == "/" then return string.sub(name, i + 1) end
    end
    return name
  end
  local function dateStr(v)
    if v == nil then return nil end
    local s = tostring(v)
    if s == "nil" then return nil end
    return s
  end
  local filtered, byName = {}, {}
  for i = 1, #rows do
    local r = rows[i]
    if r.status == status then
      r.parentName = parentName(r.parent)
      table.insert(filtered, r)
      byName[r.name] = r
    end
  end
  local childrenOf, roots = {}, {}
  for i = 1, #filtered do
    local r = filtered[i]
    local p = r.parentName
    if p ~= nil and byName[p] ~= nil then
      childrenOf[p] = childrenOf[p] or {}
      table.insert(childrenOf[p], r)
    else
      table.insert(roots, r)
    end
  end
  local dateField = "opened"
  if status == "done" then dateField = "resolved" end
  local function sortRows(list)
    table.sort(list, function(a, b)
      local da, db = dateStr(a[dateField]) or "", dateStr(b[dateField]) or ""
      if da ~= db then return da < db end
      return baseName(a.name) < baseName(b.name)
    end)
  end
  sortRows(roots)
  for _, list in pairs(childrenOf) do sortRows(list) end
  local lines, visited = {}, {}
  local function render(r, depth)
    if visited[r.name] then return end
    visited[r.name] = true
    local indent = string.rep("  ", depth)
    local label = baseName(r.name)
    local d = dateStr(r[dateField])
    local line = indent .. "- [[" .. r.name .. "|" .. label .. "]]"
    if d then line = line .. " (" .. dateField .. " " .. d .. ")" end
    if depth == 0 and r.parentName ~= nil and byName[r.parentName] == nil then
      line = line .. " (parent: [[" .. r.parentName .. "]])"
    end
    table.insert(lines, line)
    local kids = childrenOf[r.name]
    if kids then
      for i = 1, #kids do render(kids[i], depth + 1) end
    end
  end
  for i = 1, #roots do render(roots[i], 0) end
  return table.concat(lines, "\n")
end
```
