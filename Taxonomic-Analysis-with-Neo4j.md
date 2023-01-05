- Interaction pairs by kingdom:

`match (n:Taxon)-[r]->(m:Taxon) where id(n) > id(m) and r.inverted = "true" and exists(n.kingdomName) and exists(m.kingdomName) with n.kingdomName as kingdom1,m.kingdomName as kingdom2,type(r) as int, count(*) as total return kingdom1,int,kingdom2,total order by total desc`

