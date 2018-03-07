Sample Scenario: A Line Manager [LM], a custom role, is able to access its _related_ Project Tasks and Projects by default. The LM's role definition has no subsidiaries selected(Setup > User Roles > Manage Roles > Line Manager > Subsidiaries). Additionally the ALLOW CROSS-SUBSIDAIRY RECORD VIEWING is also NOT enabled for this role.

When a Line Manager views a task record, he is able to do so even if the originating Project belongs to a different subsidiary. The subsidiary I'm referring to is the one in the Employee record. 

For example:

| Line Manager role | Actual Behavior | Expected Behavior |
| ------------- | ------------- | ----- |
| No subsidiaries specified on role level      | Project Task are viewable even if the parent Project belongs to a different  subsidiary(i.e. Project's subsidiary is UK) | Project Task should not be viewable and should adhere to it's Project subsidiary as indicated in the employee record's subsidiary |
| ALLOW CROSS-SUBSIDIARY RECORD VIEWING = FALSE|  |  |
| Employee record's subsidiary is Australia      | Project Task whose Project belongs to UK are viewable | Project Tasks whose parent Project's subsidiary under Australia should only be viewable |

WORKAROUND:
Deploy below SuiteScript 2.0 source code to fix this 'permission' loophole when viewing Project Tasks in which its parent Project belongs to a different subsidiary.

> Important: Administrator roles are exempted for this script. Feel free to add other roles(maybe Full Access) in `(user.roleId == 3)` as desired.<br />
> Whenever the logged in role has subsidiary/subsidiaries selected under role definition, the script will not proceed

```javascript
/**
* @NApiVersion 2.x
* @NScriptType UserEventScript
* @NModuleScope SameAccount
*/
define(['N/runtime', 'N/search', 'N/error'],
    function(runtime, search, error) {
        function beforeLoad(scriptContext) {
            // Check logged-in role value
            var user = {
                roleId: runtime.getCurrentUser().role,
                userIntId: runtime.getCurrentUser().id
            }
            // Exclude Admin from script rules as per customer
            log.debug('scriptContext.type', scriptContext.type);
            if ((user.roleId == 3) || (scriptContext.type == 'create')) return;
            // Check employee subsidiary
            var userSubOnEmpRec = search.lookupFields({
                type: 'employee',
                id: user.userIntId,
                columns: ['subsidiary']
            });
            log.debug('userSubOnEmpRec', userSubOnEmpRec);
            // Check role subsidiary selection if no subsidiary is selected
            var userRoleSubs = search.lookupFields({
                type: search.Type.ROLE,
                id: user.roleId,
                columns: ['subsidiaries']
            });
            log.debug('userRoleSubs', userRoleSubs);
            // If no sub selected on role, take sub on employee to determine if it should be viewed or not
            if (userRoleSubs.length == null) {
                // Obtain Project Task's project
                var projTask = scriptContext.newRecord;
                var projId = projTask.getValue({
                    fieldId: 'company'
                });
                log.debug('projId', projId);
                // Get Project Subsidiary
                var projSubs = {};
                var projSubs1 = {};
                var actualProjSub = '';
                projSubs = search.lookupFields({
                    type: search.Type.JOB,
                    id: projId,
                    columns: ['subsidiary']
                });
                projSubs1 = search.lookupFields({
                    type: search.Type.PROJECT_TEMPLATE,
                    id: projId,
                    columns: ['subsidiary']
                });
                // Check if projSubs is 0. This means that it was coming from a Project Template.
                if (!isEmpty(projSubs)) {
                    actualProjSub = projSubs.subsidiary[0].value
                }
                if (!isEmpty(projSubs1)) {
                    actualProjSub = projSubs1.subsidiary[0].value
                }
                log.debug('actualProjSub', actualProjSub);
                // Check if same subsidiary
                if (actualProjSub != userSubOnEmpRec.subsidiary[0].value) {
                    log.debug('FIN CHECK', 'ALL CONFIRMED');
                    var errorObj = error.create({
                        name: 'USER EVENT ENFORCED ERROR',
                        message: 'Permission Violation: The Project Task you want to view does not belong to your group',
                        notifyOff: true
                    });
                    throw errorObj.message;
                }
            }
        }
        function isEmpty(obj) {
            for (var prop in obj) {
                if (obj.hasOwnProperty(prop))
                    return false;
            }
            return JSON.stringify(obj) === JSON.stringify({});
        }
        return {
            beforeLoad: beforeLoad
        };
    });
```