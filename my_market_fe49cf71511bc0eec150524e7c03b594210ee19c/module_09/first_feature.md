# 🥇 My first feature
The first part of my Filtered Quest Board shows open photography assignments so Fico can see what work is available.

## 📋 My listings

```csv
id,side,what,description,when,price,unit,by,taken_by
g1,offer,Professional headshots,Thirty-minute portrait session with five edited photos,Dec 12,80,dollars,Jordan,
g2,request,Product photography,Photograph six products on a plain background,Dec 13,120,dollars,Alex,
g3,offer,Real estate photography,Interior and exterior photos for one property listing,Dec 14,150,dollars,Casey,
g4,request,Community event photography,Cover a two-hour event and deliver an edited gallery,Dec 15,180,dollars,Taylor,
g5,offer,Family portraits,Outdoor family session with ten edited photos,Dec 16,100,dollars,Sam,
g6,request,Restaurant menu photography,Shoot eight dishes for an updated online menu,Dec 17,140,dollars,Riley,
```
{: .dataset #listing }

[My listings](#)
{: .datagrid source="listing" #my_list columns="what, side, when, price, unit, by, taken_by" height="230" }

[One listing](#)
{: .form master="my_list" #one_listing editable="true" title="📝 One listing — pick it in the list" }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }

## 🧪 My proof

```gherkin
Feature: Filtered Quest Board
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
    Then it stays taken by the same person
    :::python
    first_taker = str(self.list.row.taken_by or "").strip()
    assert first_taker, "the listing has no taker after the first click"

    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button found for the second click"
    take.click()

    assert str(self.list.row.taken_by or "").strip() == first_taker, "the listing was retaken — second click changed the taker"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }