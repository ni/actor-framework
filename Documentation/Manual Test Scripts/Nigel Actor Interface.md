# Nigel Actor Interface Manual Regression Test

Run this test after changing the Nigel helpers, the providers they call, or the provider package layout. It supplements the [Actor Framework Project Providers manual test script](Manual%20Test%20Script%20for%20Actor%20Framework%20Project%20Providers.docx), which covers the project menus rather than direct calls to the helper VIs.

## Verify the installed package

1. In a clean LabVIEW 2020 test instance, build the [provider package specification](../../Providers/Actor%20Framework%20Project%20Providers%202024%20for%202020.vipb) with VIPM and install the resulting package with its declared dependencies. Restart LabVIEW after installation.
2. Under `<LabVIEW>\resource\Framework\Providers`, verify that `NigelActorInterface` sits alongside `AddActor`, `AddActorInterface`, and `MessageMakerProvider`. Verify that it contains the six VIs listed below.
3. Verify that none of the six helpers are installed in `<LabVIEW>\vi.lib\ActorFramework\Scripting`. Open each helper from its installed location and confirm that it loads with no missing dependencies or broken run arrow. Do not load helper or provider VIs from the source checkout for this test.

## Exercise the installed helpers

Open and save a new LabVIEW project in a scratch directory. Enable VI Scripting if it is not already enabled. In the same project context, use a temporary caller VI to invoke the installed helpers with the inputs shown on their connector panes. Use disposable files only; several helpers modify and save files. After each call, check for no error on `error out` where exposed and verify the resulting LabVIEW item, not just the absence of an error.

| Installed helper | Test and expected result |
| --- | --- |
| `Create Actor.vi` | Create `NigelTestActor` under `My Computer`. Verify that the actor library is added to the project, contains the actor class, and that the class inherits from `Actor.lvclass`. |
| `Set Actor Private Class Data.vi` | Set the test actor's private data to include a numeric `Count` field. Reopen the class private data control and verify that the field has the requested name and type. |
| `Create Actor Method.vi` | Create `Set Count.vi` on the test actor. Verify that the method is a member of the actor class. Give it a numeric `Count` input on its connector pane and save it before the message test. |
| `Create Message Class for Actor.vi` | Generate a message for `Set Count.vi`. Verify that `Set Count Msg.lvclass` is added to the actor library, that `Send Set Count.vi` exposes the numeric input, and that the message's `Do.vi` calls the actor method. |
| `Create Interface for Actor.vi` | Create `NigelTestInterface` in the scratch project. Verify that the generated item is a LabVIEW interface added to the saved project and can be reopened without missing dependencies. |
| `Delete Case Structure.vi` | Create and save a scratch VI with a top-level case structure wired to an indicator. Call the helper on that VI. Reopen the file and verify that the structure and broken wires left by its removal are gone. |

Save, close, and reopen the scratch project. Verify that the generated actor, method, message, and interface reload from disk. Record the LabVIEW and provider package versions and the result of each check.