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