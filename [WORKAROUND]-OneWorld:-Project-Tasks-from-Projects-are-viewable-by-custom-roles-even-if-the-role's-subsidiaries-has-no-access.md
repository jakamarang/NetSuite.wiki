Pre-requisites:
- OneWorld = True
- Projects Feature is enabled
- Project Management Feature is enabled.

By design, when a user is assigned to a role which is not shared to any subsidiary, user should only be allowed to access Projects & the related Tasks assigned to same subsidiary as the user's employee record.

Example:
- Employee's Name = Employee A
- Subsidiary on the Employee Record = Parent Subsidiary
- Role = Line Manager <br />
    a. Role > Allow Cross Subsidiary Record Viewing = Disabled<br />
    b. Subsidiary = None is selected<br />

Based on these configuration, when Employee A access his/her Line Manager role he/she should only see the Projects & the tasks assigned to the Parent Subsidiary.

However, that is not the case.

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