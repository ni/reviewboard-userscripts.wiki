## Add owners

```js
          const rolesToUsers = {};
          for (const line of owners.innerText.split('\n').filter(l => l.match(/^\.niconfig/))) {
            const [role, usersForTheRole] = line.replace('.niconfig', '').replace(/\s/gi, '').split(':', 2);
            rolesToUsers[role.toLowerCase()] = usersForTheRole.split(',');
          }


// TODO: Add owners button.
// const addOwners = document.createElement('button');
// addOwners.innerText = 'Add Owners';
// addOwners.addEventListener('click', () => {
//   console.log(rolesToUsers, reviewRequest);
//   swal.fire({
//     html: "TODO" + rolesToUsers
//   });
// });
// owners.append(addOwners);
```

## Interesting reviews

Personal test review: https://review-board.natinst.com/r/337087/
Big: https://review-board.natinst.com/r/337938/
Lots of groups but no people: https://review-board.natinst.com/r/338270/